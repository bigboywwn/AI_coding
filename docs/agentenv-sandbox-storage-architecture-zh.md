# Agent 沙箱存储架构

本文以 BoostKit AgentENV `f0ab9d9` 的 Firecracker + ublk 路径为基线，以两个 Agent 共享浏览器镜像为例。前五章梳理现有实现。第六章先说明现有共享仓库的能力，再讨论如何保留原 `sandbox_id` 跨节点接管。[BoostKit AgentENV 源码](https://gitcode.com/boostkit/AgentENV) · [AgentENV 架构](https://kvcache-ai.github.io/AgentENV/v0.2.2/internals/architecture.html)

## 1. 业务场景和存储需求

| 启动方式 | 典型场景 | 状态归属 | 存储需求 |
| --- | --- | --- | --- |
| 从同一模板反复冷启动 | Agent RL 的任务尝试、独立评测和一次性工具调用 | 模板按版本共享。任务工作树、临时文件属于单次尝试，结束后导出补丁或评分 | 多实例复用只读层和节点缓存。重点是并发启动吞吐量，以及从发起启动到工具可用的延迟 |
| 继续已有会话 | 云 Agent 工作沙箱、有状态浏览器或桌面工具，以及需要保留中间进度的 RL 任务 | 工作文件通常归工作区。浏览器的用户资料和进程归工具会话，取决于隔离和生命周期设计 | 活跃写入走实例私有磁盘。只需延续文件时，可让新进程重新加载。需要继续原进程时，要成对保留磁盘状态与内存快照，并保存对应的 VM 执行状态 |

例如，RL 的十次修复尝试可共用同一代码与依赖模板，各写各的工作树。编译器和普通测试可在任务沙箱里运行，独立评测沙箱可以只接收补丁。云 Agent 则可以在工作沙箱中保留草稿，在独立的浏览器沙箱里保留登录会话。能否分成独立沙箱，取决于状态归属、权限边界和复用周期。[Agent 沙箱场景分类](agent-sandbox-scenarios-zh.md)

本文将**模板**用于描述新实例的启动基线，将**检查点**用于描述一次可恢复的保存结果。对完整 VM，检查点包含同一代的磁盘层链、内存层链和 VM 执行状态。持久化 Pause 完成保存并停止 VM 后，节点可以回收运行资源。只暂停 vCPU 时，VM 仍可持有内存。[AgentENV 生命周期](https://kvcache-ai.github.io/AgentENV/v0.2.2/concepts/custom-extension/lifecycle-hooks.html)

## 2. AgentENV、Firecracker、OverlayBD 和底层存储的系统架构

| 组件 | 职责 | 接口和持有的状态 |
| --- | --- | --- |
| **AgentENV** | 解析镜像和检查点，决定何时启动、暂停、封存、恢复和发布 | 用本地 Unix Socket RPC 让 ublk 守护进程创建设备、封存或删除设备。调用 Firecracker API 并传入宿主机设备路径和状态文件路径。管理实例和产物的引用 |
| **Firecracker** | 运行 microVM，向客户机提供 virtio-blk，保存和恢复 vCPU、虚拟设备及内存布局等执行状态 | 客户机的 `/dev/vdb` 对应一个宿主机 ublk 设备。恢复时，另一只读 ublk 设备可以作为 `File` 内存后端，由 Firecracker 映射到客户机 RAM |
| **OverlayBD** | 把有顺序的只读层和可选的可写层组合成一块逻辑盘 | 北向由 Linux ublk 接收读、写和 FLUSH 等请求。南向通过文件接口读写本地层，通过远端适配器按偏移读取 Registry 或对象存储中的只读层 |
| **底层存储** | 持有层文件、状态文件和持久记录 | 宿主文件系统及其 SSD 承载活跃可写层与本地缓存。OCI Registry 承载镜像。共享 POSIX 或 S3 兼容仓库可以承载发布后的检查点 |

```text
控制    AgentENV ──Unix Socket RPC──▶ uvm-ublk-daemon
                 └─Firecracker API──▶ Firecracker

磁盘    客户机 /dev/vdb ──virtio-blk──▶ Firecracker ──▶ 宿主机 /dev/ublkbN
        ──ublk 队列──▶ Rust OverlayBD ──▶ 本地 upper / 共享只读层 / 远端 blob

内存    内存层链 ──▶ 另一只读 /dev/ublkbM ──File + mmap──▶ Firecracker 的客户机 RAM
执行    vm_state.bin ──▶ Firecracker 快照加载接口
```

OverlayBD 运行在 `uvm-ublk-daemon` 进程内，由 AgentENV 仓库内的 Rust 实现处理运行时 I/O。标准 OCI 层的转换路径可以调用独立的 `overlaybd-create`、`overlaybd-apply` 和 `overlaybd-commit` 工具。准备好的原生 OverlayBD 镜像可以直接交给 Rust 运行时。南向的活跃 `upper` 以文件形式打开。若底层是远端块卷，可以由宿主机挂载其文件系统来承载这些文件。[AgentENV OCI 转换工具](https://github.com/kvcache-ai/AgentENV/blob/main/storage/overlaybd/src/tools/README.md) · [设备管理入口](https://github.com/kvcache-ai/AgentENV/blob/main/storage/ublk-daemon/src/server.rs)

## 3. OverlayBD 的 OCI 发布约定与示例

**OCI 定义镜像如何描述和分发。** 镜像 manifest 用 `config` 描述运行配置，用有顺序的 `layers[]` 引用层，每个描述符有 `digest`、`size` 和 `mediaType`。标准 OCI tar 层按文件路径表达增删改，删除用 whiteout 表达。OverlayBD 原生镜像沿用 OCI manifest 和 Registry 分发协议，层 blob 则提供一组可按偏移读取的块数据和逻辑地址索引。识别这些 blob 需要支持 OverlayBD 发布约定的运行时。[OCI manifest](https://github.com/opencontainers/image-spec/blob/main/manifest.md) · [OCI 层和 whiteout](https://github.com/opencontainers/image-spec/blob/main/layer.md) · [AgentENV 的层识别](https://github.com/kvcache-ai/AgentENV/blob/main/src/image/oci_image.rs)

以两个浏览器模板版本为例。`browser:v1` 由基础系统层和安装 Chromium 的层组成。`browser:v2` 在相同的两层上再加一层，更新 `/etc/chromium/policies/managed/policy.json`。两者各有一个 manifest，可以共享相同摘要的层。启动 `v2` 时解析的是 `v2` 的 manifest，已有相同层的缓存就复用缓存。转换成 OverlayBD 时，转换工具把对应 tar 层应用到父层形成的文件系统，封存此次改变的块。更新策略文件可能同时改变文件数据块、目录或 inode 等文件系统元数据块。这些变化一起进入第三个块层。

| 仓库中的描述 | 标准 `browser:v2` | 转换后另行发布的 `browser:v2-obd` |
| --- | --- | --- |
| manifest 引用 | `A` 基础系统 tar、`B` Chromium tar、`C` 策略变更 tar | `A′` 基础系统块层、`B′` Chromium 块层、`C′` 策略变更产生的块层 |
| 第三层中的变化 | 文件路径及其新内容 | 若干逻辑区间，以及每个区间对应的层内数据位置 |
| AgentENV 首次启动 | 缺少转换缓存时下载 tar 层并转换，缓存可复用的产物 | 解析出只读层配置，从仓库按范围读取索引及启动所需块。后续仍可以按需取块 |

该版本可根据 OverlayBD 专用 `mediaType` 识别原生层，也可识别 `mediaType` 沿用 OCI tar、但 `containerd.io/snapshot/overlaybd/blob-digest` 等于该描述符 `digest` 的约定。后一种例子里，Registry 返回的 blob 字节本身就是封存的 OverlayBD 层，可采用 ZFile 压缩。另有把块层再包装进真实 tar 的约定，此时 annotation 指向内部 blob，摘要与外部描述符不同，此版常规加载路径会拒绝该类层。原生 manifest 可以由镜像标签引用，也可以在启用相应配置时作为标准镜像的 OCI referrer 被发现。[AgentENV 镜像格式分类](https://github.com/kvcache-ai/AgentENV/blob/main/src/image/oci_image.rs) · [OCI referrer 发现](https://github.com/kvcache-ai/AgentENV/blob/main/src/image/resolver.rs) · [原生层发布描述符](https://github.com/kvcache-ai/AgentENV/blob/main/src/snapshot/repository/backends/common/acr/manifest.rs)

## 4. AgentENV OverlayBD 的组件、数据和索引

| 组件 | 如何配合 |
| --- | --- |
| `uvm-ublk-daemon` 和 `OverlaybdTarget` | 守护进程按 `image.json` 打开层链、注册 ublk 设备并运行队列。Target 把扇区地址和数量换算成字节偏移与长度，交给 `ImageFile` |
| `ImageFile`、`ComboIndex` | 打开和切换层链。合并只读层的区间索引，重叠处取最新层。读时先查当前 `upper`，再用合并后的只读索引填补空隙。显式零区间和始终未映射的区间读作零 |
| LSMT `ReadOnlyIndex`、`MutableIndex` | 只读索引以有序区间保存，二分定位后扫描。可写索引用 `BTreeSet` 保存。混合和日志模式可以从 `upper.index` 回放映射 |
| `VirtualFile` 与 ZFile | 通过本地文件或远端适配器按偏移读数据。ZFile 将未压缩的逻辑文件偏移换算到压缩块，再解压相应数据 |

一个原始封存 LSMT 层的布局是 `文件头 → 数据区 → 最终索引 → 对齐填充 → 文件尾`。文件尾记录虚拟容量、索引起点和条目数。索引条目占 16 字节，逻辑位置和长度以 512 字节为单位，条目指向层内的数据偏移并可标记零区间。层文件只保存自身映射的数据。比如 10 GiB 逻辑盘的完整地址范围是 20,971,520 个 512 B 扇区，单层文件可以远小于 10 GiB。合并索引会更新区间的来源，数据仍留在各原层文件。RocksDB 用于 AgentENV 的暂停记录和缓存等元数据，LBA 查找由 LSMT 完成。[LSMT 磁盘格式](https://github.com/kvcache-ai/AgentENV/blob/main/storage/overlaybd/src/lsmt/format.rs) · [区间索引](https://github.com/kvcache-ai/AgentENV/blob/main/storage/overlaybd/src/lsmt/index.rs) · [层链装配](https://github.com/kvcache-ai/AgentENV/blob/main/storage/overlaybd/src/lsmt/file/stack.rs)

**首次写和覆盖写。** 浏览器 A 与 B 分别有一个 `/dev/vdb`，它们共享模板 `T1`，各有自己的 `upper.data` 和 `upper.index`。以新建运行时层默认的混合模式为例，A 第一次写虚拟盘 `[6, 14) KiB`，OverlayBD 把 8 KiB 追加到 `upper.data` 的位置 `P`，写入一条区间映射。下面每种第二笔写入都从这个状态出发。

| 第二笔写入范围 | 本地数据文件操作 | 本次新增映射 |
| --- | --- | --- |
| `[16, 20) KiB`，离散 | 追加 4 KiB | `[16, 20)` |
| `[6, 14) KiB`，完全重合 | 从 `P` 覆盖 8 KiB | 无 |
| `[8, 11) KiB`，落在旧区间内 | 从 `P + 2 KiB` 覆盖 3 KiB | 无 |
| `[4, 9) KiB`，左侧部分重叠 | 追加左侧 2 KiB，从 `P` 覆盖 3 KiB | `[4, 6)` |
| `[12, 17) KiB`，右侧部分重叠 | 从 `P + 6 KiB` 覆盖 2 KiB，追加右侧 3 KiB | `[14, 17)` |
| `[4, 16) KiB`，包住旧区间 | 两侧各追加 2 KiB，中间覆盖 8 KiB | `[4, 6)`、`[14, 16)` |

覆盖只针对**当前**可写层已有的映射。如果对应块仅存在于 `T1` 或已封存的旧层，仍在当前 `upper` 分配空间。对 `[4, 9) KiB` 的例子，纯日志模式把 5 KiB 全部追加，再用新映射覆盖这段逻辑范围。稀疏模式按固定文件偏移写入，重开时可根据文件的已分配区间重建映射。[混合、日志和稀疏写入实现](https://github.com/kvcache-ai/AgentENV/blob/main/storage/overlaybd/src/lsmt/file/readwrite.rs) · [本地读写和覆盖案例](agentenv-overlaybd-browser-local-io-zh.md)

## 5. 浏览器沙箱的冷启动、快照保存、恢复和存储需求

### 冷启动

AgentENV 解析 `T1`，从本地缓存或仓库取得层引用，请求守护进程组装共享 `lowers` 并创建 A 的空 `upper`。Firecracker 加载客户机内核和工具启动盘，客户机用 `/dev/vdb` 挂载浏览器系统盘。B 从同一个 `T1` 冷启动时，共用只读数据，并创建它自己的空 `upper`。内核镜像、工具启动盘与浏览器根文件系统层分别配置。标准 OCI 转换会产生层下载、转换写入和本地空间开销。原生镜像可先读取文件头尾和索引，再根据启动访问读取所需块。[AgentENV Firecracker 配盘](https://github.com/kvcache-ai/AgentENV/blob/main/src/sandbox/firecracker/sandbox.rs) · [镜像与缓存布局](https://kvcache-ai.github.io/AgentENV/v0.2.2/internals/persistence-artifact-inventory.html)

### 持久化 Pause

浏览器 A 已打开标签页并登录。AgentENV 先暂停 vCPU，为同一代检查点生成下面三组产物。`mem_image.json` 和 `rootfs/image.json` 描述层链，每个配置可能引用多份层文件。

| 状态 | 保存动作 | 本代主要产物 |
| --- | --- | --- |
| VM 执行状态 | AgentENV 调用补丁版 Firecracker 的 `/snapshot/create`，写出完整的 vCPU、虚拟设备及内存布局等状态 | `vm_state.bin` |
| **内存快照** | Firecracker 的 `/vm/dirty-memory-ranges` 给出要采集的区间。AgentENV 用 `process_vm_readv` 把选中页直接复制到新的内存 LSMT 层，保存内存镜像偏移索引，省去中间的 `mem.bin` | `mem_image.json`、`mem_overlaybd/overlaybd.commit`，以及仍需引用的旧内存层 |
| **磁盘状态** | AgentENV 请求 ublk 守护进程封存旧 `upper`。OverlayBD 将最终索引和文件尾追加到旧 `upper.data`，生成只读层 `S1`。旧 `upper.index` 的运行时日志由封存索引接替 | `rootfs/image.json`、`rootfs/snapshot.commit`，以及模板 `T1` 和仍需的旧磁盘层 |

内存采集按 **4 KiB 页**校验，连续页可形成更长的 I/O。首次保存可形成基础内存层 `M0`。从 `M0` 恢复后再次保存可产生 `M1`，未覆盖页沿用 `M0`。脏页查询可保留标记，同一 VM 进程中的多次采集可能重复包含同一页。磁盘封存一般复用旧数据区，同文件系统可把封存文件 `rename` 到本代目录，跨文件系统需要复制。连续两次磁盘保存可得到 `T1 + S1 + S2`，两层在重叠处由 `S2` 优先。只有达到策略条件时，才压实运行时私有后缀并写出新的合并层。[内存采集和磁盘封存](https://github.com/kvcache-ai/AgentENV/blob/main/src/sandbox/firecracker/overlaybd_snapshot.rs) · [Firecracker 页区间选择](https://github.com/YXalix/firecracker-aenv/blob/v1.15.1-patch-v3/src/vmm/src/vstate/vm.rs#L285) · [磁盘封存与切换层链](https://github.com/kvcache-ai/AgentENV/blob/main/storage/overlaybd/src/image/image_file.rs)

暂停产物生成后，AgentENV 用本地 `$AENV_HOME/persisted-sandboxes/records.db` 中的 `sandbox_id` 关联本代目录和恢复配置，默认以同步 WAL 提交记录，再更新实例状态并停止 VM。该 RocksDB 记录支持 AgentENV 服务重启后重新注册暂停实例。镜像缓存单独维护层引用和保护关系。共享快照仓库的提交是另一步。[暂停记录实现](https://github.com/kvcache-ai/AgentENV/blob/main/src/orchestrator/persistence/file_backed.rs) · [暂停和恢复状态管理](https://github.com/kvcache-ai/AgentENV/blob/main/src/orchestrator/service.rs) · [暂停产物和恢复](agentenv-browser-sandbox-memory-disk-snapshots-zh.md)

### Resume

AgentENV 查找该代恢复配置，按磁盘链 `T1 + S1` 创建 `/dev/vdb` 的宿主机后端和新 `upper`。内存链由**另一个**宿主机只读 ublk 设备呈现给 Firecracker，Firecracker 以 `mmap(MAP_PRIVATE)` 建立客户机 RAM 映射，按缺页读入数据。VM 对这些页的写入留在私有 RAM。Firecracker 同时读取本代 `vm_state.bin`，恢复 vCPU 和虚拟设备。多次加载同一检查点都读取同一份 `vm_state.bin`，之后持久化 Pause 会为下一代写一份新文件。[AgentENV 内存恢复](https://kvcache-ai.github.io/AgentENV/v0.2.2/internals/architecture.html#memory-snapshot-restore) · [Firecracker 内存映射](https://github.com/YXalix/firecracker-aenv/blob/v1.15.1-patch-v3/src/vmm/src/vstate/memory.rs#L595)

### 存储接口、I/O 特征和生命周期

| 路径 | I/O 特征 | 存储接口和完成条件 |
| --- | --- | --- |
| 冷启动和磁盘读 | 先读索引，再按启动工作集读取数据。一次客户机读可拆成来自不同层的多个片段 | 本地按偏移读取。远端只读层使用范围读或本地缓存，对象或共享文件应在引用有效期内可读。关注缓存冷热时从启动请求到浏览器可用的延迟 |
| 运行时磁盘写 | 混合模式既追加也做局部覆盖，`upper.index` 可将新增映射批量写入。例中的 2 KiB 追加和 3 KiB 覆盖是 OverlayBD 发出的文件 I/O | 本地文件系统支持按偏移读写、扩展文件及同步。收到 FLUSH 后先写出待提交的索引记录，再同步数据文件和已有的索引文件。稀疏模式还依赖空洞查询及相应的稀疏文件语义 |
| 持久化 Pause | 内存按选中页读源进程、写新层。执行状态每代整体写。磁盘主要追加封存索引，跨文件系统复制和压实才会写出较多磁盘数据 | 本地文件系统支持封存、同步及同文件系统重命名。记录与产物完整后才能恢复本代。发布到远端以完整产物及引用提交为边界 |
| Resume | 先打开配置、状态和层索引。RAM 恢复按需缺页读取，磁盘继续按 LBA 读。冷缓存时，VM 开始执行后仍可能访问远端 | 底层需提供低延迟的离散范围读，或由本地缓存吸收请求。分别观察到 VM 可运行、到浏览器可响应，以及恢复后的首次交互延迟 |

LSMT 的 512 B 寻址单位、内存采集的 4 KiB 页、宿主文件 I/O 和 SSD 实际提交大小属于不同层次。队列、页缓存、压缩和文件系统会影响 SSD 看到的请求尺寸与连续性。实例删除或恢复后，暂停记录和过期本地产物可进入清理流程。仍被运行实例、有效检查点或模板引用的层须继续保留，缓存副本可按缓存策略回收。[块请求转发](https://github.com/kvcache-ai/AgentENV/blob/main/storage/ublk/src/impls/overlaybd_target.rs) · [本地文件后端](https://github.com/kvcache-ai/AgentENV/blob/main/storage/overlaybd/src/backend/local.rs) · [AgentENV 产物生命周期](https://kvcache-ai.github.io/AgentENV/v0.2.2/internals/persistence-artifact-inventory.html)

## 6. 跨节点共享存储方案架构

### 现有能力

AgentENV 的 `SnapshotRepository` 可配置为共享 POSIX 文件系统或 S3 兼容对象存储。节点 A 显式发布检查点后，节点 B 可以通过 `snapshot_id` 或别名读取该代的完整配置和必要层，创建新的沙箱实例。这个路径所需的恢复资料来自共享仓库，A 本地的 `records.db` 仍负责按原 `sandbox_id` 管理 A 的普通 Pause/Resume。现有 Gateway 和 Scheduler 维护的实例路由绑定用于将请求转发到节点。保留原 `sandbox_id` 跨节点接管，还需要协调恢复代、实例归属和路由切换。[AgentENV 分布式控制面](https://kvcache-ai.github.io/AgentENV/v0.2.2/internals/architecture.html#distributed-control-plane) · [共享仓库的产物和恢复](https://kvcache-ai.github.io/AgentENV/v0.2.2/internals/persistence-artifact-inventory.html)

### 方案建议

| 数据 | 放置位置 | 使用方式 |
| --- | --- | --- |
| 活跃 `upper`、运行目录、缓存 | 各节点本地 SSD | 随机读写、追加和覆盖在本地完成。恢复节点创建自己的新 `upper`。节点本地仍可用 RocksDB 管镜像缓存等状态 |
| 冷镜像 | 共享 OCI Registry，或可被所有恢复节点读取的镜像仓库 | 用 manifest 和 blob 的不可变摘要固定版本。共享基础层，各节点按需缓存 |
| 内存快照、封存磁盘层、`vm_state.bin` | 共享 POSIX 或对象仓库 | 上传/导入不可变产物。按内容去重层。每代检查点清单固定内存层链、磁盘层链、状态文件、校验信息与运行时兼容信息 |
| 原实例的恢复入口和归属 | 共享控制面，可用 etcd | 用 `sandbox_id` 定位最新已发布检查点、代号、生命周期和所有者。用事务协调接管，并驱动原实例路由更新 |

**etcd 可以接替本地 `records.db` 在跨节点 Pause/Resume 路径中的实例记录职责。** 持久实例记录保存检查点引用和 `owner_epoch`。另设带租约的所有者键，用于观察节点持有情况。租约到期可以删除临时键，持久的 `sandbox_id` 与检查点引用仍可读取。接管使用一致性读和比较事务，按记录修订号、状态和所有者代号更新。Watch 可以通知路由更新。本地缓存、构建日志和可选 P2P 目录仍按各自用途管理。[etcd 事务和租约](https://etcd.io/docs/v3.6/learning/api/) · [etcd API 一致性保证](https://etcd.io/docs/v3.6/learning/api_guarantees/)

1. **A 生成并发布检查点。** 暂停浏览器，封存本地 `upper`，生成内存层和状态文件。将新产物写入共享仓库，确认清单引用的整条层链均可读。A 停止旧 VM，控制面核验所有者代号，再用事务将实例标为已暂停并更新检查点引用。跨节点 Pause 的成功响应以这笔提交完成为准。
2. **B 按原实例接管。** 确认 A 已停止或被隔离后，B 通过比较事务取得新的所有者代号，将实例标为恢复中。B 从同一清单组装 RAM 和磁盘，重新创建本地 `upper`，加载 `vm_state.bin`。VM 就绪后再将实例标为可用并切换路由。
3. **处理故障和回收。** A 在提交前故障时，B 只能使用上一代已提交检查点。A 的本地未封存写入可能丢失。B 恢复失败可以重试同一代，控制面保留最新成功提交的引用。租约过期只说明所有权失去续期，硬故障接管还要靠节点隔离或等价的防双活机制保证旧实例无法继续服务和产生副作用。回收未发布产物时要留出上传宽限期。回收已发布的层前，需要检查模板、保留检查点和运行中实例的引用。

此方案把远端写入集中在检查点发布阶段。需要验证的指标包括从发起 Pause 到跨节点可恢复的时间、恢复节点首次可响应的延迟、本地 `upper` 覆盖写尾延迟，以及模拟节点故障时可恢复到哪一代。部署前还需验证 Firecracker 版本、CPU 兼容性和附加磁盘的恢复条件。[Firecracker 快照兼容性](https://github.com/firecracker-microvm/firecracker/blob/main/docs/snapshotting/snapshot-support.md) · [现有运行时和 RocksDB 边界](agentenv-overlaybd-runtime-and-recovery-zh.md)
