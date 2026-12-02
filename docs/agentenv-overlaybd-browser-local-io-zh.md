# 浏览器沙箱的 OverlayBD 本地磁盘 I/O

以两台 Firecracker VM 各自运行一个 Chromium 会话为例。浏览器模板已经落在宿主机文件系统，两台 VM 共用模板，每个会话有自己的磁盘变化。本文讨论**浏览器系统盘的磁盘状态**。VM 内存快照和虚拟机设备状态单独管理。实现以 BoostKit AgentENV 源码 `f0ab9d9` 为准。

## 1. 北向设备与南向文件的映射

每台 VM 在客户机里都把浏览器系统盘看成 `/dev/vdb`。AgentENV 为每台 VM 生成一份运行时 `image.json`，请求 ublk 守护进程创建宿主机块设备，再通过 `user-rootfs` 路径把该设备交给 Firecracker。Firecracker 通过 virtio-blk 把它呈现给客户机。OverlayBD 的多层文件共同提供一块盘的地址空间。

```text
客户机 A /dev/vdb → Firecracker A → 宿主机 /dev/ublkb12 → OverlayBD 配置 A
                                                         ├─ lowers → 共享 L0、L1
                                                         └─ upper  → A/upper.data、A/upper.index
客户机 B /dev/vdb → Firecracker B → 宿主机 /dev/ublkb13 → OverlayBD 配置 B
                                                         ├─ lowers → 同一份 L0、L1
                                                         └─ upper  → B/upper.data、B/upper.index
```

设备编号仅作示例。`L0`、`L1` 可以分别承载基础系统和安装 Chromium 后的块级变化，合起来是模板 `T1`。A 和 B 的配置引用同一组宿主机文件。各自已落盘的 Cookie、历史记录和对应文件系统元数据，则进入各自的可写层。AgentENV 的工具启动盘 `/dev/vda` 和可选的独立用户资料卷各有自己的设备配置。[AgentENV 磁盘配置](https://github.com/kvcache-ai/AgentENV/blob/main/src/sandbox/firecracker/sandbox.rs) · [OverlayBD 设备与层配置](https://github.com/containerd/overlaybd/blob/main/docs/standalone-usage.md) · [AgentENV 本地产物说明](https://github.com/kvcache-ai/AgentENV/blob/main/docs/src/internals/persistence-artifact-inventory.md)

## 2. 读请求如何定位层文件

虚拟容量定义客户机可以访问的地址范围。比如模板和运行时虚拟盘都是 10 GiB 时，按 LSMT 的 512 字节单位计算，逻辑地址是 LBA 0 到 20,971,519。原始封存层依次包含文件头、数据区、索引区、对齐填充和文件尾。文件尾记录索引的位置。每个 16 字节的索引条目描述一个区间的逻辑起点、长度、层内数据偏移等信息。模板可以只保存有映射的数据段，所以层文件的数据量可以小于虚拟容量。

1. ublk 将请求的起始扇区与扇区数转成字节偏移与长度。
2. OverlayBD 先查当前可写层索引，再用合并后的只读层索引补齐未覆盖的区间。一条读请求可以拆成来自多层的多段读取。显式零标记和所有层都未映射的区间直接返回零。
3. 对每个有数据的区间，OverlayBD 得到**目标层文件、层内偏移和读取长度**，再向宿主机文件系统发起按偏移读。文件系统负责把文件偏移映射到设备逻辑块。若两台 VM 都未改过同一段，读请求可以命中同一个本地模板文件的同一个偏移。

假设模板对虚拟盘上的 `[6, 14) KiB` 有映射。A 第一次写过该段后，再读会命中自己的 `upper.data`。B 读自己磁盘的同一地址，仍使用模板映射。[ublk 请求入口](https://github.com/kvcache-ai/AgentENV/blob/main/storage/ublk/src/impls/overlaybd_target.rs) · [LSMT 索引查找](https://github.com/kvcache-ai/AgentENV/blob/main/storage/overlaybd/src/lsmt/index.rs) · [层内读写实现](https://github.com/kvcache-ai/AgentENV/blob/main/storage/overlaybd/src/lsmt/file/readwrite.rs)

## 3. 首次写与不同区间的覆盖写

以下以新建运行时可写层默认使用的 `hybridLogStructured` 为例。所有区间均为虚拟盘字节偏移，单位为 KiB，采用左闭右开区间。

**首次写。** A 向 `[6, 14)` 写 8 KiB。当前可写层没有这段的映射，OverlayBD 将这 8 KiB 追加到 `upper.data` 的文件末尾 `P`，并记录 `[6, 14) → P`。运行时索引随后按这个位置提供数据。磁盘索引日志写到 `upper.index`，可以按配置批量写入。对于完整覆盖请求范围的扇区，OverlayBD 可以直接写入请求提供的数据。[AgentENV 默认配置](https://kvcache-ai.github.io/AgentENV/v0.2.2/configuration/reference.html) · [首次写与索引日志实现](https://github.com/kvcache-ai/AgentENV/blob/main/storage/overlaybd/src/lsmt/file/readwrite.rs)

**第二次写。** 以下每行都独立从上述首次写后的状态开始，未写到的区间保留原数据。

| 第二次写入的虚拟盘区间 | `upper.data` 的操作 | 新增索引记录 |
| --- | --- | --- |
| `[16, 20)`，与旧区间不相交 | 追加全部 4 KiB | 1 条，描述 `[16, 20)` |
| `[6, 14)`，完全重合 | 在 `P` 原地覆盖 8 KiB | 0 条 |
| `[8, 11)`，完全落在旧区间内 | 在 `P + 2 KiB` 原地覆盖 3 KiB | 0 条 |
| `[4, 9)`，左侧部分重叠 | 追加 `[4, 6)` 的 2 KiB，在 `P` 覆盖 `[6, 9)` 的 3 KiB | 1 条，描述 `[4, 6)` |
| `[12, 17)`，右侧部分重叠 | 在 `P + 6 KiB` 覆盖 `[12, 14)` 的 2 KiB，追加 `[14, 17)` 的 3 KiB | 1 条，描述 `[14, 17)` |
| `[4, 16)`，包住旧区间 | 分别追加两端各 2 KiB，在 `P` 覆盖中间的 8 KiB | 2 条，分别描述 `[4, 6)` 和 `[14, 16)` |

以 `[4, 9)` 为例，新增映射是 `[4, 6) → P + 8 KiB`，原来的 `[6, 14) → P` 仍有效。后者包含第二次写入的 3 KiB 和第一次保留下来的 5 KiB。对于同一次请求跨多个已有区间与空隙的情况，OverlayBD 按同样的规则逐段处理。已有区间指**当前可写层已分配的位置**。如果数据只在共享模板或上一次封存的只读增量里，新写入仍落到当前可写层。[混合模式拆分与写入](https://github.com/kvcache-ai/AgentENV/blob/main/storage/overlaybd/src/lsmt/file/readwrite.rs)

另外两种可写层模式有不同的落盘方式：

- **`logStructured`**。第二次的 `[4, 9)` 全部追加到同一个数据文件的末尾，索引日志新增一条记录。新的内存映射覆盖 `[4, 9)`，旧映射保留 `[9, 14)`。旧版字节仍可占用文件空间，压实重写时可只保留有效区间。
- **`sparse`**。数据位于稀疏文件中的固定偏移，即文件头大小加虚拟盘偏移。重复写入覆盖同一文件位置。运行时维护内存映射，重开时根据文件的数据区间重建索引。该模式只有 `upper.data`。

三种模式都在当前可写层中完成普通写入。**磁盘状态封存**时，AgentENV 将当前可写层封成只读增量 `S1`，在快照配置中记录 `T1 + S1`。恢复后的新写入进入新的可写层。这个阶段才切换层文件。封存可以在旧数据文件尾部追加索引和文件尾，压实重写是独立的整理操作。[磁盘封存和重新叠层](https://github.com/kvcache-ai/AgentENV/blob/main/storage/overlaybd/src/image/image_file.rs) · [AgentENV 暂停与恢复生命周期](https://kvcache-ai.github.io/AgentENV/v0.2.2/concepts/custom-extension/lifecycle-hooks.html)

## 4. 对南向本地文件系统和设备的接口要求

| 路径 | 接口或等价语义 | 用途与完成条件 |
| --- | --- | --- |
| 打开映射 | 打开普通文件，获取文件长度（`fstat` 或等价接口） | 只读层可供多个实例同时打开。打开时按文件长度和元数据定位文件尾、索引和数据区。 |
| 按偏移读 | `pread` 或 io_uring 的等价操作 | 从指定文件偏移取模板或私有层的字节。OverlayBD 按映射将各段放回读请求的相应位置。 |
| 按偏移写 | `pwrite` 或 io_uring 的等价操作 | 日志模式需要支持在指定的文件末尾偏移扩展文件。混合模式还需要覆盖已有文件区间。一次写成功后，覆盖后的字节可通过 OverlayBD 读回。持久化由下面的同步操作确认。 |
| 显式持久化 | `fsync`（实现调用 `sync_all`） | 当 ublk 收到 FLUSH 时，OverlayBD 先提交待写的索引记录，再同步数据文件和存在的索引文件。调用成功表示这一轮文件同步完成。文件内容同步和目录项持久化是不同操作。 |
| 稀疏层创建与重开 | `ftruncate`、`lseek(SEEK_DATA/SEEK_HOLE)` | 稀疏模式需要能创建含空洞的文件，并能可靠区分数据和空洞，否则重开时会把空洞误认成覆盖了只读层。 |
| 稀疏层的 discard | Linux `fallocate`，同时设置 `FALLOC_FL_PUNCH_HOLE` 和 `FALLOC_FL_KEEP_SIZE` | 保持文件长度，释放被区间完整覆盖的文件系统块，部分块可以清零。日志模式使用零映射。混合模式还可以保留旧的文件位置，后续写入时复用。 |
| 磁盘状态封存 | 创建文件、同文件系统内 `rename` | 将封存文件移到快照路径，写入新的层配置。目标在另一文件系统时，AgentENV 先在同文件系统内封存，再复制并同步目标文件。 |

这里的南向接口首先是 **Linux 文件接口**。SSD 通过宿主机文件系统接收块读写及持久化所需的刷新请求。LSMT 的 512 字节映射单位、索引记录长度和上例中的 2 KiB、3 KiB 文件写，属于不同层次。文件系统可拆分、合并或延迟提交，SSD 看到的写入大小和连续性要在设备侧观察。[AgentENV 本地文件后端](https://github.com/kvcache-ai/AgentENV/blob/main/storage/overlaybd/src/backend/local.rs) · [Linux 按偏移读写](https://man7.org/linux/man-pages/man2/pwrite.2.html) · [Linux 文件同步](https://man7.org/linux/man-pages/man2/fsync.2.html) · [Linux 空洞查询](https://man7.org/linux/man-pages/man2/lseek.2.html) · [Linux 文件打洞](https://man7.org/linux/man-pages/man2/fallocate.2.html)

## 5. 混合写入的取舍

两次磁盘封存之间，如果浏览器反复更新同一批虚拟磁盘区间，混合模式可复用文件空间和映射，减少文件增长和之后整理旧数据的工作。纯追加在部分重叠写入时可以将数据连续写到文件尾。多个沙箱各自追加时，SSD 仍可能看到交错的写入。SSD 收到同一设备地址的覆盖写后，通常由 FTL 将新数据写到另一个 NAND 页，再更新映射。上面的数字是文件级区间推导。比较两种模式的收益，需要在同一负载下分别观察文件增长、设备写入大小和分布、写延迟以及 SSD 写放大。[SSD 地址映射与写放大](https://semiconductor.samsung.com/news-events/tech-blog/a-brief-history-of-data-placement-technologies/)
