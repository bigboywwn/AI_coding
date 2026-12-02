# AgentENV OverlayBD 实现与恢复的存储依赖

本文基于 BoostKit AgentENV 源码 `f0ab9d9`，以浏览器沙箱的可写系统盘 `/dev/vdb` 为例。从层文件恢复磁盘时，OverlayBD 读取自身的 LSMT 区间索引，用 Linux ublk 将层链呈现为一块宿主机设备。RocksDB 用在 AgentENV 的实例记录和缓存管理等路径上。**磁盘状态和内存快照始终分别组装。**

## 1. 运行时组件

```text
控制路径  AgentENV Server → Unix Socket RPC → uvm-ublk-daemon
                                             创建设备、封存、释放
数据路径  客户机 /dev/vdb → Firecracker → 宿主机 /dev/ublkbN
                          → ublk 队列 → OverlaybdTarget → ImageFile
                          → LSMT 区间索引 → 本地层文件或远端只读 blob
```

| 组件 | 职责 |
| --- | --- |
| **AgentENV Server** | 解析 OCI 镜像或已保存快照，决定使用的层配置和可写模式，通过 RPC 请求创建设备，并把设备路径配置给 Firecracker。 |
| **`uvm-ublk-daemon`** | 独立进程。生成运行时 `image.json`，准备私有可写层，持有 OverlayBD 镜像对象，并管理 ublk 设备和队列。 |
| **`OverlaybdTarget`** | 将内核提交的起始扇区和扇区数转成字节偏移和长度，并按读、写、FLUSH 等操作调用 `ImageFile`。 |
| **`ImageFile` 与 LSMT** | 持有只读层链及可选的可写层，解析请求区间由哪份文件、哪个文件偏移提供。 |
| **`VirtualFile` 后端** | 提供按偏移读写。模板和封存层可以来自文件、OCI Registry 或 S3 兼容对象仓库。活跃的可写层由本地文件接口承载。远端块卷可以通过宿主文件系统承载这些文件。 |

[AgentENV 架构](https://kvcache-ai.github.io/AgentENV/v0.2.2/internals/architecture.html) · [设备管理入口](https://github.com/kvcache-ai/AgentENV/blob/main/storage/ublk-daemon/src/server.rs) · [块请求分发](https://github.com/kvcache-ai/AgentENV/blob/main/storage/ublk/src/impls/overlaybd_target.rs)

## 2. LSMT 索引如何组成逻辑块设备

LSMT 是 OverlayBD 的层文件格式。封存层保存数据区、索引区和文件头尾。文件尾提供虚拟容量、索引偏移和条目数。每条磁盘索引记录占 **16 字节**，描述逻辑起点、长度、层内偏移、零标记和层标识。LSMT 用 512 字节作为地址和长度的单位。

1. **打开层链。** 运行时 `image.json` 按从旧到新的顺序列出 `lowers`，例如共享模板 `T1` 和已封存增量 `S1`。OverlayBD 打开对应文件或 blob，读取每层头尾和索引。带 ZFile 压缩的层通过 ZFile 将原始文件偏移映射到压缩块。
2. **合并只读索引并叠加可写层。** Rust 运行时按逻辑区间合并只读索引，重叠处使用最新层。结果是有序数组，查询用二分找到起点，再顺序扫描命中的区间。可写层的内存索引用 `BTreeSet`，日志和混合模式重开时回放 `upper.index`。`ComboIndex` 负责把两侧查询结果组合起来。合并后的索引只保存映射，数据留在原层文件里。
3. **注册块设备。** 守护进程根据镜像虚拟容量和扇区参数创建 ublk 设备并启动队列。设备节点 `/dev/ublkbN` 就绪后，AgentENV 用该路径给 Firecracker 配置一块盘。客户机通过 `/dev/vdb` 读写。只读数据可以按需从层文件取入。

上面的块映射由 LSMT 的二进制记录构建和查询，运行时无需用 LBA 访问 RocksDB。[LSMT 索引格式](https://github.com/kvcache-ai/AgentENV/blob/main/storage/overlaybd/src/lsmt/format.rs) · [只读层装配](https://github.com/kvcache-ai/AgentENV/blob/main/storage/overlaybd/src/lsmt/file/stack.rs) · [区间查询](https://github.com/kvcache-ai/AgentENV/blob/main/storage/overlaybd/src/lsmt/index.rs) · [OverlayBD 设备与层配置](https://github.com/containerd/overlaybd/blob/main/docs/standalone-usage.md)

## 3. 读、写和封存

**读。** `ComboIndex` 先查当前 `upper`，再用只读索引补齐未覆盖的区间。一次 8 KiB 的读可以拆成两段，前 4 KiB 从私有 `upper.data` 读取，后 4 KiB 从封存层 `S1` 的相应文件偏移读取。OverlayBD 把两段填回同一个请求缓冲区。显式零标记及所有层均未映射的区间返回零。

**写。** 所有新写入进入当前 `upper`。以默认的混合模式为例，先写 `[6, 14) KiB`，再写 `[4, 9) KiB`，第二笔拆为 2 KiB 追加和 3 KiB 原地覆盖。追加区间新增索引，覆盖区间沿用已有映射。纯日志模式将第二笔全部追加，再更新映射。收到 FLUSH 后，OverlayBD 先提交待写索引，再同步数据文件和存在的索引文件。[只读和可写索引组合](https://github.com/kvcache-ai/AgentENV/blob/main/storage/overlaybd/src/lsmt/index.rs) · [读写与同步实现](https://github.com/kvcache-ai/AgentENV/blob/main/storage/overlaybd/src/lsmt/file/readwrite.rs)

**封存。** 持久化暂停使用 `create_snapshot_and_restack()`。守护进程持有镜像写锁，将旧 `upper` 标记为封存并写出待提交的索引记录。随后提取仍有效的映射，将最终索引和封存文件尾追加到旧 `upper.data`。在同一文件系统内，旧数据文件可以通过 `rename` 移为 `snapshot.commit`。目标目录跨文件系统时，先在源文件系统封存，再复制到目标目录。守护进程开启新的 `upper`，把已封存层加入只读链。AgentENV 写出快照的 `rootfs/image.json` 记录这条链。

原地封存保留原数据区。需要整理过多的旧层或失效字节时，压实操作会将有效区间复制到新文件。显式发布是另一阶段，负责把快照记录和封存产物提交到共享仓库。[封存及切换层链](https://github.com/kvcache-ai/AgentENV/blob/main/storage/overlaybd/src/image/image_file.rs) · [压实和跨文件系统保存](https://github.com/kvcache-ai/AgentENV/blob/main/src/sandbox/firecracker/overlaybd_snapshot.rs)

## 4. RocksDB 在本地暂停和恢复中的职责

### 暂停实例记录

默认位置是 `$AENV_HOME/persisted-sandboxes/records.db`。这是 AgentENV 进程内打开的 RocksDB。键是 `sandbox_id`，值是 JSON，包含记录版本、生命周期、沙箱元数据、该代产物目录和序列化的后端恢复配置。后端配置包含 `vm_state.bin`、内存和磁盘的 OverlayBD 配置路径及虚拟容量。内存页、磁盘块和 VM 状态文件的内容存放在独立产物中。

| 阶段 | 记录操作 | 文件和运行时操作 |
| --- | --- | --- |
| **持久化暂停** | 等采集成功后写入 `Paused` 记录，默认使用同步 WAL。 | 先分配 `artifacts/<sandbox_id>/<uuid>/` 并生成对应产物。DB 写入成功后更新内存状态，然后尝试停止 VM。 |
| **AgentENV 服务重启** | 扫描并解析已有记录，将通过校验的暂停实例注册回内存状态。 | 检查恢复配置中的必要文件。实例暂时保持暂停，等 Resume 请求再恢复 VM。 |
| **开始恢复** | 将该记录标记为 `Resuming`。 | 使用已加载的配置打开内存层和磁盘层，组装设备，加载 Firecracker 状态。 |
| **恢复结束或失败** | 成功后尝试删除暂停记录。正常失败且完成回滚时将记录改回 `Paused`。 | 运行中的 VM 继续持有所需的层。若服务在恢复期间崩溃，重启后发现遗留的 `Resuming` 记录，这版实现会清理该记录及其暂停产物。 |

RocksDB 的同步写确认的是 DB 记录。恢复还需要该记录引用的文件和层可以访问。[本地暂停记录实现](https://github.com/kvcache-ai/AgentENV/blob/main/src/orchestrator/persistence/file_backed.rs) · [暂停和恢复状态管理](https://github.com/kvcache-ai/AgentENV/blob/main/src/orchestrator/service.rs) · [持久化产物清单](https://kvcache-ai.github.io/AgentENV/v0.2.2/internals/persistence-artifact-inventory.html#orchestrator-persistence)

### 其他本地 RocksDB

| 数据库 | 保存内容和作用 |
| --- | --- |
| `image-cache/metadata/` | 记录镜像配置引用的本地层、最近使用时间和保护引用。暂停前保护恢复仍需使用的本地缓存层。服务重启后，启用 GC 的路径先重建暂停实例的保护关系，再启动缓存维护。 |
| `<p2p.store_dir>/iroh/catalog.db` | 启用 P2P 时，索引当前节点能提供哪些产物。实际文件字节由 iroh blob store 承载。 |
| `$AENV_HOME/template-builds/` | 模板构建任务的本地日志。涉及重新构建模板时的任务管理。 |

[镜像缓存保护](https://github.com/kvcache-ai/AgentENV/blob/main/src/image/cache/service.rs) · [P2P 产物传输](https://kvcache-ai.github.io/AgentENV/v0.2.2/internals/persistence-artifact-inventory.html#p2p-artifact-transport) · [模板构建日志](https://github.com/kvcache-ai/AgentENV/blob/main/src/api/impls/image_build.rs)

## 5. 各阶段依赖的存储

| 阶段 | 节点本地 | 共享或远端 |
| --- | --- | --- |
| **镜像冷启动** | Firecracker 二进制、客户机内核、工具启动盘、运行目录及私有 `upper`。镜像缓存保存配置、已转换的层或按需读取的远端块。 | 从 OCI 引用启动时，访问镜像仓库的 manifest 和所需 blob。原生 OverlayBD 层可以按需远读，标准 OCI 层缺少转换产物时需要拉取并转换。直接使用本地镜像层时走文件路径。 |
| **持久化暂停** | 本地 `upper`、分配给本实例的快照目录和暂停记录库。快照目录分别保存磁盘封存层、内存快照层及 `vm_state.bin` 等产物。 | 普通 Pause 保存当前实例。显式发布时将记录和产物提交到共享仓库。 |
| **同一节点恢复暂停实例** | 暂停配置引用的文件、兼容的运行时依赖、重新创建私有 `upper` 的本地空间。 | 层链引用远端父层时，后续读请求仍可能访问仓库或对象存储。 |
| **另一节点从已发布快照启动** | 重新生成内存和磁盘的运行时配置，创建本地磁盘 `upper`。OSS 路径将 `vm_state.bin` 取到本地缓存，POSIX 路径可直接引用共享文件。 | 已发布的快照目录、执行状态和层，由共享 POSIX 文件系统或 S3 兼容对象仓库提供。P2P 可以加速分发。 |

[镜像与快照存储布局](https://kvcache-ai.github.io/AgentENV/v0.2.2/internals/persistence-artifact-inventory.html) · [多节点部署依赖](https://kvcache-ai.github.io/AgentENV/v0.2.2/deployment/static-multi-node.html) · [对象仓库恢复](https://github.com/kvcache-ai/AgentENV/blob/main/src/snapshot/repository/backends/oss/resolver.rs)

## 6. 共享仓库和原节点 RocksDB 的边界

**共享仓库用 `snapshot_id` 或别名定位已发布的检查点。本地 `records.db` 用 `sandbox_id` 定位暂停实例。** 例如浏览器实例 `browser-A` 从模板启动，登录网站后做普通 Pause。节点 A 用本地记录定位这次暂停的产物。将这一代显式发布为快照 `checkpoint-1` 后，节点 B 可用这个别名从仓库取得磁盘层链、内存层链和 `vm_state.bin`，在自己的节点上启动新沙箱。这个路径无需读取 A 的 `records.db`。

要让节点 B 按原 `sandbox_id` 接管实例，还需要共享控制面维护实例到最新检查点的绑定、生命周期状态和当前归属，并协调接管，避免两个节点同时运行同一实例。把这份记录移到共享控制面后，本地暂停记录库才可以退出该实例恢复路径。现有 AgentENV 的共享仓库支持从已发布检查点启动，原实例的普通 Pause/Resume 仍由所属节点管理。[节点与沙箱绑定](https://kvcache-ai.github.io/AgentENV/v0.2.2/internals/architecture.html#distributed-control-plane) · [已发布快照与暂停实例的产物边界](https://kvcache-ai.github.io/AgentENV/v0.2.2/internals/persistence-artifact-inventory.html)

相关文档见 [浏览器沙箱的本地磁盘 I/O](agentenv-overlaybd-browser-local-io-zh.md) 和 [浏览器沙箱的内存快照与磁盘状态保存恢复](agentenv-browser-sandbox-memory-disk-snapshots-zh.md)。
