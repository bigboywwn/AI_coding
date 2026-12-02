# 浏览器沙箱的内存快照与磁盘状态保存恢复

以 BoostKit AgentENV `f0ab9d9`、Firecracker microVM 和可写浏览器系统盘为例。讨论的是**持久化 Pause/Resume**。一次暂停会产生同一检查点的三组状态：客户机内存、虚拟磁盘和 Firecracker 执行状态。OverlayBD 分别组织内存和磁盘的层。Firecracker 用一种层恢复 RAM，用另一种层恢复浏览器系统盘。

## 1. 暂停时保存什么

| 状态 | 谁生成 | 主要产物 |
| --- | --- | --- |
| 客户机内存 | Firecracker 提供要读取的内存区间，AgentENV 读取页内容并生成 OverlayBD 层 | `mem_image.json`、`mem_overlaybd/overlaybd.commit` 和引用的旧内存层 |
| 浏览器磁盘 | AgentENV 让 ublk 守护进程封存当前 OverlayBD 可写层 | `rootfs/image.json`、`rootfs/snapshot.commit` 和引用的模板或旧磁盘层 |
| VM 执行状态 | Firecracker 序列化 vCPU、虚拟设备和内存布局等状态 | `vm_state.bin` |

持久化暂停先停止 vCPU。本例中，AgentENV 先调用 Firecracker 的状态快照接口，再采集并封装内存，随后封存浏览器磁盘。三组产物配套恢复同一次暂停时的运行状态。轻量 `vPause` 则保留 Firecracker 进程，并可对内存做后台换出。进入持久化暂停时才走本文的快照生成路径。[快照生成入口](https://github.com/kvcache-ai/AgentENV/blob/main/src/sandbox/firecracker/sandbox.rs) · [AgentENV 暂停配置](https://github.com/kvcache-ai/AgentENV/blob/main/docs/src/configuration/reference.md)

## 2. 内存快照

### 保存

1. **Firecracker 保存执行状态。** AgentENV 调用补丁版 Firecracker 的 `/snapshot/create`，生成 `vm_state.bin`，这条路径省去中间的原始内存文件 `mem.bin`。[Firecracker 快照接口实现](https://github.com/YXalix/firecracker-aenv/blob/v1.15.1-patch-v3/src/vmm/src/persist.rs#L162)
2. **Firecracker 列出要采集的页。** `/vm/dirty-memory-ranges` 返回 Firecracker 进程中的源虚拟地址、内存镜像中的目标偏移和区间长度。目标偏移按内存区域在镜像里的顺序计算。KVM 默认使用脏页跟踪，关闭跟踪时以 `mincore` 选取驻留页。查询逻辑上保留脏标记，同一个 VM 进程里的后续采集可能再次包含已报告的页。[Firecracker 页区间选择](https://github.com/YXalix/firecracker-aenv/blob/v1.15.1-patch-v3/src/vmm/src/vstate/vm.rs#L285) · [区间 API](https://github.com/kvcache-ai/AgentENV/blob/main/thirdparty/firecracker-client/firecracker.yaml)
3. **AgentENV 读取并封装页内容。** 用 `process_vm_readv` 读取 Firecracker 进程中选定的内存区间。这份代码按 4 KiB 页校验输入，将数据和索引直接写成一个只读 LSMT 层 `mem_overlaybd/overlaybd.commit`。最终索引记录内存镜像偏移到层文件中字节位置的映射。本地内存层默认是原始 LSMT，可以配置为 ZFile 压缩。[内存采集及层文件生成](https://github.com/kvcache-ai/AgentENV/blob/main/src/sandbox/firecracker/overlaybd_snapshot.rs) · [内存快照配置](https://github.com/kvcache-ai/AgentENV/blob/main/docs/src/configuration/reference.md)
4. **记录完整的内存层链。** 首次从干净 VM 保存时，可以只有基础内存层 `M0`。从 `M0` 恢复并再次保存，会生成新层 `M1`，再用 `mem_image.json` 记录 `M0 + M1`。AgentENV 可以在层数达到相应条件时压实部分层。[内存层链实现](https://github.com/kvcache-ai/AgentENV/blob/main/src/sandbox/firecracker/overlaybd_snapshot.rs)

例如浏览器更新了 JavaScript 堆中的对象，相关内存页被选中后进入新层。恢复该页时，有新层映射就使用新层，未被覆盖的页沿用旧层。

### 恢复

AgentENV 按 `mem_image.json` 组装内存层链，创建或复用**一个宿主机只读 ublk 设备**。它把设备路径以 `mem_backend = File` 的方式交给 Firecracker，同时传入 `vm_state.bin`。Firecracker 将该设备通过 `mmap(MAP_PRIVATE)` 映射为客户机 RAM，页面按需取入。浏览器继续运行时，对页的修改通过写时复制进入该 VM 的私有内存。再次持久化暂停时，AgentENV 再采集选中的页生成新内存层。[AgentENV 内存恢复](https://kvcache-ai.github.io/AgentENV/v0.2.2/internals/architecture.html#memory-snapshot-restore) · [Firecracker 内存映射实现](https://github.com/YXalix/firecracker-aenv/blob/v1.15.1-patch-v3/src/vmm/src/vstate/memory.rs#L595)

## 3. 浏览器磁盘状态

### 保存

1. **运行中的写入落到私有可写层。** 以日志或混合模式为例，`upper.data` 保存新写入的数据，`upper.index` 记录虚拟磁盘区间到数据文件偏移的映射。Chromium 已落盘的 Cookie、历史记录和相应文件系统元数据都通过浏览器系统盘写入。
2. **暂停时封存可写层。** OverlayBD 把当前有效索引和文件尾追加到旧 `upper.data`。AgentENV 将封存文件放到 `rootfs/snapshot.commit`。这份文件可以自带数据和索引作为只读层打开。原先的可写索引日志由封存时写入的最终索引接替。
3. **保存磁盘层链。** `rootfs/image.json` 引用共享模板 `T1`、仍需要的旧磁盘层和本次封存的层 `S1`。在不压实的示例中，首次保存后的磁盘配置是 `T1 + S1`。[可写层封存实现](https://github.com/kvcache-ai/AgentENV/blob/main/storage/overlaybd/src/lsmt/file/readwrite.rs) · [封存文件移动和重新叠层](https://github.com/kvcache-ai/AgentENV/blob/main/storage/overlaybd/src/image/image_file.rs) · [磁盘快照配置生成](https://github.com/kvcache-ai/AgentENV/blob/main/src/sandbox/firecracker/overlaybd_snapshot.rs)

### 恢复

AgentENV 用 `rootfs/image.json` 组装 `T1 + S1`，再为可写系统盘配置新的 `upper`。这组层提供**另一个宿主机 ublk 设备**。Firecracker 将它作为 virtio-blk 磁盘交给客户机，也就是浏览器沙箱的 `/dev/vdb`。读上次已落盘的 Cookie 可以命中 `S1`，更新 Cookie 会写进新 `upper`。下一次封存可形成 `S2`，磁盘链随之变为 `T1 + S1 + S2`，或由 AgentENV 按策略压实。[AgentENV 磁盘恢复代码](https://github.com/kvcache-ai/AgentENV/blob/main/src/sandbox/firecracker/sandbox.rs)

## 4. 恢复时的两条设备路径

```text
M0 + M1 等内存层 → 宿主机只读 ublk → Firecracker 内存后端 → 客户机 RAM
T1 + S1 + 新 upper → 宿主机磁盘 ublk → Firecracker virtio-blk → 客户机 /dev/vdb
vm_state.bin → Firecracker 的快照加载接口
```

**一个层链提供一个设备。** 内存层无论有几层，客户机都通过 RAM 地址访问它。磁盘层无论有几层，客户机都通过同一块 `/dev/vdb` 访问它。内存层按内存镜像偏移查索引，磁盘层按虚拟磁盘偏移查索引。

## 5. 保存位置和生命周期

- **暂停当前实例。** 在启用持久化的部署里，暂停产物保存在 `persisted_sandbox_store_path` 下该实例的快照目录。暂停记录关联内存层链、磁盘层链和 `vm_state.bin`，用于恢复这个实例。
- **发布快照或模板。** AgentENV 可以把上述产物及元数据提交到独立的快照仓库。仓库可以配置为共享 POSIX 文件系统 `posix_fs` 或 S3 兼容对象存储 `oss`。已封存的内存层和磁盘层仍分别管理。设置仓库后，发布走仓库，普通暂停仍走暂停实例的持久化路径。

[AgentENV 快照产物和持久化边界](https://github.com/kvcache-ai/AgentENV/blob/main/docs/src/internals/persistence-artifact-inventory.md) · [快照仓库配置](https://kvcache-ai.github.io/AgentENV/v0.2.2/configuration/reference.html)

### 快照文件的新建与原地覆盖

**每次持久化暂停都会生成一代新的快照产物。** Firecracker 在新目录里写一份完整的 `vm_state.bin`，AgentENV 将本次采集的内存页写成新的内存层。同一检查点被多次恢复时，Firecracker 每次都读取对应的 `vm_state.bin`。磁盘的 `snapshot.commit` 可以复用当前的 `upper.data`，追加最终索引和文件尾后，在同一文件系统内移到新目录。目标目录位于另一文件系统时，AgentENV 先在原文件系统封存，再复制到目标目录。[Firecracker 状态文件读写](https://github.com/YXalix/firecracker-aenv/blob/v1.15.1-patch-v3/src/vmm/src/persist.rs) · [AgentENV 磁盘层封存与移动](https://github.com/kvcache-ai/AgentENV/blob/main/src/sandbox/firecracker/overlaybd_snapshot.rs)

**客户机磁盘数据的原地覆盖发生在运行时可写层。** 混合模式会覆盖当前 `upper.data` 中已有映射的数据区间，稀疏模式按固定文件偏移覆盖，纯日志模式则向文件尾追加。封存后的层供后续读取，新写入进入下一代 `upper`。[OverlayBD 可写层实现](https://github.com/kvcache-ai/AgentENV/blob/main/storage/overlaybd/src/lsmt/file/readwrite.rs)

### 从本地写入到跨节点复用

1. **节点 A 本地写入。** 浏览器运行时，虚拟磁盘的新写入进入节点 A 本地 SSD 上的私有 `upper`。混合模式需要的原地覆盖由本地文件系统处理，每笔写入无需等待共享仓库提交。
2. **封存后发布。** AgentENV 把当前 `upper` 封存为磁盘增量 `S1`。显式发布快照时，AgentENV 将封存层及其引用纳入共享 POSIX 文件仓库或 S3 兼容对象仓库。普通持久化暂停只完成当前实例的保存，发布成功后其他节点才能通过共享仓库定位这一代产物。
3. **节点 B 重建磁盘。** 节点 B 获取层引用，读取共享模板 `T1` 及包含 `S1` 在内的全部所需只读层，再在自己的本地 SSD 上创建新的可写层。浏览器磁盘的读写从这组层继续。

若要让节点 B **接着运行原来的浏览器进程**，还要加载同一检查点的内存快照和 `vm_state.bin`。[AgentENV 多节点共享存储](https://kvcache-ai.github.io/AgentENV/v0.2.2/deployment/static-multi-node.html) · [快照发布与运行时层解析](https://github.com/kvcache-ai/AgentENV/blob/main/docs/src/internals/persistence-artifact-inventory.md)
