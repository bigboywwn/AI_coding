# 昇腾 950 上 Mooncake 的 D2D 与 RH2D 传输时序

本文分析 Ascend 950PR / 950DT（A5），源码基线为 2026-12-01 取得的 Mooncake 社区 main `dadc68a`，以及 HIXL `1aa97f0`。重点是 Mooncake classic TE 和 TENT 的 `ascend_direct`，另列 TENT 的 MemFabric 后端。HIXL 的协议支持、Mooncake 的适配、上游实测是三个不同的证据层级。图中“本地”指调用 TE 的一端，“远端”指持有对端内存的进程或节点。同机测试中的远端进程也可能在同一物理服务器上。[Mooncake 源码](https://github.com/kvcache-ai/Mooncake/tree/dadc68a83d7c139e25b0732a8d6fb4ae83965acd/mooncake-transfer-engine) · [HIXL 源码](https://github.com/hicann/hixl/tree/1aa97f0bc64ffcb7cff03d856f0a513437f93200)

## 路径一览

**D2D** 有两个操作方向。WRITE 把本地 HBM 写到远端 HBM（D2rD），READ 把远端 HBM 读到本地 HBM（rD2D）。**RH2D** 在本文专指由计算端读取远端 DDR，并写入本地 HBM（rH2D）。反向写回是 D2rH。源和目的的位置不能推出谁提交了请求。

| 后端或通道 | D2D | RH2D | 每批由谁提交、谁执行 | 适用范围与证据 |
| --- | --- | --- | --- | --- |
| Device UB CTP，`ub_ctp:device` | 两端 HBM | 远端 Host 内存取得设备可访问地址后读入 HBM | Host 提交，发起端 AI CPU 通信算子调用 HCOMM | 同一网络实例的 Device UB 端点。图 2 |
| 纯 URMA，`ub_ctp` | Device 端点到 Device 端点 | 发起端 Device 端点读远端 Host 端点上的 DDR | Host 提交；本地图示方向选择 Device 通道，由 AI CPU 发起 | 同一网络实例、配置匹配的 Device 和 Host UB CTP 端点。图 3 |
| Device UBoE / UBG | 两端 HBM | Device 端点通过映射地址访问远端 DDR | Host 提交，AI CPU 通信算子调用 HCOMM | 双方按端点配置选择 `uboe:device` 或 `ub_rtp:device`（UBG）。HIXL 有两种协议的 rH2D 实测。图 2 |
| Host RoCE，`roce:host` | 网卡可访问的 HBM 之间传输 | 网卡从已注册远端 DDR 读入已注册本地 HBM | Host 提交，Host HCOMM 或原生 verbs 驱动网卡 | 两端必须有匹配的 Host RoCE 配置。950 的这条路径对 Host 内存分配方式有要求。图 4 |
| HIXL 独立 `ubmem` 通道 | 有 D2D 示例 | 地址映射和内存分配满足要求时可访问对端内存；950 限同一 server | Host 下发批量 AI CPU 任务或逐项提交 ACL 拷贝 | 不能据此推断可读另一台服务器的 DDR。图 5 |
| TENT `memfabric` | 批量读写 | 两端内存类型、协议及驱动支持时可批量读写 | 普通 TE 请求由 Host 提交；GVA 直接映射另有设备访问入口 | Mooncake 将 A5 列为支持平台，实际链路由外部 MemFabric 库决定。图 6 |

HIXL 的 950 实测表列出了 UB_CTP、UB_RTP、UBoE 的 D2rD、rD2D、D2rH 和 rH2D，最小测试块为 16 KiB。它可以佐证方向支持；DSA 的“每层 M 个离散地址、每址 656 B”仍需单独测时延。HCCS 和 `roce:device` 在 HIXL 示例中归入 A2/A3。950 的 HIXL 配置采用 `roce:host`。另外，纯 URMA 的 Host **端点**表示内存接入位置，和远端 CPU 将数据读出、拼包是两种不同操作。[HIXL 协议和 950 限制](https://github.com/hicann/hixl/blob/1aa97f0bc64ffcb7cff03d856f0a513437f93200/docs/zh/api/cpp/HIXL-interface.md#L262-L284) · [A5 实测表](https://github.com/hicann/hixl/blob/1aa97f0bc64ffcb7cff03d856f0a513437f93200/benchmarks/performance.md#L9-L85) · [HIXL 示例支持矩阵](https://github.com/hicann/hixl/blob/1aa97f0bc64ffcb7cff03d856f0a513437f93200/examples/cpp/README.md#L124-L134) · [vLLM-Ascend 跨机部署说明](https://docs.vllm.ai/projects/ascend/en/main/tutorials/features/pd_disaggregation_mooncake_multi_node.html)

**配置入口。** TENT 从 `transports/ascend_direct/local_comm_res` 和 `transports/ascend_direct/global_resource_config` 读取配置，交给 HIXL。950 上由 HIXL 自动生成端点时，默认尝试 Device UB CTP、UBoE、UBG；纯 URMA、Host RoCE、独立 ubmem 各有自己的配置条件。最终可用的路径还取决于对端提供的端点。[TENT 配置传递](https://github.com/kvcache-ai/Mooncake/blob/dadc68a83d7c139e25b0732a8d6fb4ae83965acd/mooncake-transfer-engine/tent/src/transport/ascend/resource_config.cpp#L348-L371) · [HIXL 的 950 协议选择规则](https://github.com/hicann/hixl/blob/1aa97f0bc64ffcb7cff03d856f0a513437f93200/docs/zh/api/cpp/HIXL-interface.md#L262-L276)

## 图 1　ascend_direct 共用的注册、建链和提交过程

classic TE 在 Host 端按配置调用同步或异步接口。TENT 在 Host 端按本地引擎、远端引擎和 READ/WRITE 分组，交给工作线程；工作队列无法接收时，提交线程也可以直接执行。下面用 TENT 异步路径表示。初始化和注册通常做一次，建链可以按需进行。后续每批请求仍需 Host 提交。

```mermaid
sequenceDiagram
    participant A as 本地调用方
    participant T as 本地 Host 的 TE
    participant C as 本地 Host 的 HIXL
    participant S as 远端 Host 的 TE 和 HIXL
    participant X as 选中的传输通道
    T->>C: 绑定设备并初始化本地引擎，注册本地缓冲
    S->>S: 初始化远端引擎，注册允许访问的 HBM 或 DDR
    T->>T: 根据远端 segment 找到引擎和缓冲信息
    A->>T: 提交 READ 或 WRITE，以及每项的本地地址、远端地址和长度
    T->>C: 按远端及读写方向分组，调用 TransferAsync
    opt 首次访问且尚未建链
        C->>S: 配对端点，交换建链和内存访问信息
        S-->>C: 连接及可访问内存信息
    end
    C->>X: 提交这批读写
    C-->>T: 返回请求句柄
    T->>C: GetTransferStatus 查询句柄
    X-->>C: 报告该通道的完成状态
    C-->>T: COMPLETED 或失败
    T-->>A: 返回传输状态
```

这里的“远端 Host”在注册和建链阶段提供信息。以下各图中的单边读取都使用已注册的内存；没有逐行向远端 CPU 请求打包的步骤。classic 与 TENT 在 Host 如何排队、怎样查询状态上有差异，D2D/RH2D 表示的数据方向一致。[classic 按地址列表提交](https://github.com/kvcache-ai/Mooncake/blob/dadc68a83d7c139e25b0732a8d6fb4ae83965acd/mooncake-transfer-engine/src/transport/ascend_transport/ascend_direct_transport/sync_transfer_executor.cpp#L66-L80) · [TENT 分组及派发](https://github.com/kvcache-ai/Mooncake/blob/dadc68a83d7c139e25b0732a8d6fb4ae83965acd/mooncake-transfer-engine/tent/src/transport/ascend/ascend_direct_transport.cpp#L743-L833) · [HIXL 调用和完成查询](https://github.com/kvcache-ai/Mooncake/blob/dadc68a83d7c139e25b0732a8d6fb4ae83965acd/mooncake-transfer-engine/tent/src/transport/ascend/hixl_engine.cpp#L89-L121)

**同机进程有一条捷径。** 如果对端 DDR 由共享 memfd 分配，且 TENT 开启共享内存并成功映射这段地址，读请求会直接走本地 ACL Host→Device 拷贝。Host 在同一条设备流上排入数据拷贝和完成标志。跨服务器的 DDR 读取仍走下面的远端传输路径。[TENT 同机分流条件](https://github.com/kvcache-ai/Mooncake/blob/dadc68a83d7c139e25b0732a8d6fb4ae83965acd/mooncake-transfer-engine/tent/src/transport/ascend/ascend_direct_transport.cpp#L614-L625) · [ACL 拷贝和完成标志](https://github.com/kvcache-ai/Mooncake/blob/dadc68a83d7c139e25b0732a8d6fb4ae83965acd/mooncake-transfer-engine/tent/src/transport/ascend/local_copy_engine.cpp#L279-L304)

## 图 2　Device UB：D2D 直访 HBM，RH2D 读取映射后的 DDR

同一网络实例可以选择 Device UB CTP。跨实例时，HIXL 根据双方实际存在并匹配的端点选 UBoE 或 UBG。三者在 HIXL 中都进入 `UbDeviceChannel`。执行 RH2D 时，**远端 DDR 中的数据仍在 DDR**。注册阶段建立可供设备访问的地址映射，提交时转换地址；这一步无需先把 KV 复制到远端 HBM。

```mermaid
sequenceDiagram
    participant H as 本地 Host 的 TE 和 HIXL
    participant R as 远端 Host 的 HIXL
    participant K as 本地 NPU 的 AI CPU
    participant U as Device UB 通道
    participant B as 本地 HBM
    participant P as 远端 HBM 或 DDR
    R->>R: 注册 HBM；对需要映射的 DDR 建立设备地址
    H->>R: 建链时导入远端内存信息
    H->>H: 为每个区间准备本地地址、远端地址、长度
    opt RH2D 使用远端 DDR 映射
        H->>H: 将请求中的 Host 地址换成已登记的设备地址
    end
    H->>K: 读下发 HixlBatchGet，写下发 HixlBatchPut
    K->>U: 向 HCOMM 提交一批读写，必要时逐项提交
    alt rD2D 或 RH2D 读
        U->>P: 读取远端 HBM 或映射的 DDR
        P-->>U: 返回所读数据
        U->>B: 写入每项对应的 HBM 目标
    else D2rD 写
        B-->>U: 提供源 HBM 数据
        U->>P: 写入远端 HBM
    end
    U-->>K: 完成通道内的操作及同步
    Note over H,K: 同一设备流按顺序把完成标志写回 Host
    H->>H: 查询请求状态，向 TE 报告完成
```

Host 下发的是 **HIXL 通信算子**。DSA 的 Top‑K 算子在 NPU 上刚生成一组地址，不会因此自动触发 HIXL 提交。即使底层选了 AI CPU 路径，Mooncake 在图 1 的每批 Host 调用仍然存在。[通道选择](https://github.com/hicann/hixl/blob/1aa97f0bc64ffcb7cff03d856f0a513437f93200/src/hixl/cs/channel_factory.cc#L23-L46) · [DDR 注册条件](https://github.com/hicann/hixl/blob/1aa97f0bc64ffcb7cff03d856f0a513437f93200/src/hixl/cs/hixl_cs_server.cc#L81-L94) · [地址转换](https://github.com/hicann/hixl/blob/1aa97f0bc64ffcb7cff03d856f0a513437f93200/src/hixl/cs/hcomm_device_channel.cc#L552-L565) · [下发算子及完成标志](https://github.com/hicann/hixl/blob/1aa97f0bc64ffcb7cff03d856f0a513437f93200/src/hixl/cs/hcomm_device_channel.cc#L374-L445) · [设备侧批量读写](https://github.com/hicann/hixl/blob/1aa97f0bc64ffcb7cff03d856f0a513437f93200/src/ops/hixl_kernel/hixl_batch_transfer.cc#L33-L99)

## 图 3　纯 URMA：RH2D 选择本地 Device 到远端 Host 的端点对

配置 `ub_ctp` 等价于同时配置 `ub_ctp:device` 和 `ub_ctp:host`。HIXL 按**本地和远端的内存类型**选通道，随后用 READ/WRITE 决定哪个地址是数据源。源码里的 `COMM_TYPE_UB_D2H` 表示本地是 Device、远端是 Host。对这对端点执行 READ，数据正好从远端 DDR 回到本地 HBM。

```mermaid
sequenceDiagram
    participant H as 本地 Host 的 HIXL
    participant K as 本地 NPU 的 AI CPU
    participant D as 本地 Device UB 端点
    participant R as 远端 UB 端点
    participant B as 本地 HBM
    H->>H: 由两端注册表确定各地址属于 Host 还是 Device
    alt D2D
        H->>H: 选本地 Device 和远端 Device 端点
        H->>K: 下发 Get 或 Put
        K->>D: 通过 HCOMM 提交单边操作
        D->>R: READ 访问远端 HBM，或 WRITE 将本地数据写到远端 HBM
        opt READ
            R-->>B: 读回的数据写入本地 HBM
        end
    else RH2D
        H->>H: 选本地 Device 和远端 Host 端点，操作为 READ
        H->>K: 下发 Get，传入各 DDR 源地址和 HBM 目标
        K->>D: 通过 HCOMM 提交读取
        D->>R: 经远端 Host UB 端点读取已注册 DDR
        R-->>B: 写入本地 HBM 目标
    end
    Note over H,K: 按设备通道的完成标志查询，各子请求完成后整批完成
```

这里“Host 端点”也没有增加远端 CPU 的逐行 memcpy。对同实例 D2D，`link_priority` 可影响 CLOS 与 full-mesh 直连的选择；配置改变走哪条物理链路，不改变上述读写接口。[端点配对](https://github.com/hicann/hixl/blob/1aa97f0bc64ffcb7cff03d856f0a513437f93200/src/hixl/engine/endpoint_matcher.cc#L128-L145) · [按内存类型选通道](https://github.com/hicann/hixl/blob/1aa97f0bc64ffcb7cff03d856f0a513437f93200/src/hixl/engine/ub_client_handler.cc#L789-L819) · [子请求完成条件](https://github.com/hicann/hixl/blob/1aa97f0bc64ffcb7cff03d856f0a513437f93200/src/hixl/engine/ub_client_handler.cc#L663-L706)

## 图 4　Host RoCE：Host 向网卡提交，数据可直接进 HBM

`roce:host` 有两个后端。默认由 HCOMM 的 Host 通道提交；两端都设置 `roce_config.hixl_backend=true` 时走 HIXL 原生 verbs。两条路径都要先使相关内存可被网卡访问。950 上 Host RoCE 的 DDR 缓冲需使用兼容的分配方式，HIXL 文档明确排除了直接注册 `aclrtMallocHost` 分配的内存。

```mermaid
sequenceDiagram
    participant H as 本地 Host 的 HIXL
    participant C as Host HCOMM 或 verbs
    participant N as 本地与远端 RoCE 网卡
    participant R as 远端 DDR 或 HBM
    participant B as 本地 HBM
    H->>C: 建链并关联两端已注册的内存区间
    alt 默认 HCOMM
        H->>C: BatchTransfer，按操作提交 ReadNbi 或 WriteNbi
    else 原生 verbs
        H->>C: 按地址和长度构造 RDMA READ 或 WRITE 工作请求
        C->>N: ibv_post_send 提交到队列
    end
    alt RH2D 或 rD2D
        N->>R: 读取远端 DDR 或 HBM
        R-->>N: 返回数据
        N->>B: 写入本地 HBM
    else D2rD
        B-->>N: 提供本地 HBM 数据
        N->>R: 写入远端 HBM
    end
    alt 默认 HCOMM
        H->>C: 查询完成标志
    else 原生 verbs
        C->>N: 检查完成队列，按需完成 HBM 可见性处理
        C-->>H: 返回请求完成状态
    end
```

原生 verbs 对读入本地 HBM 的请求，还会按目标设备收集需要 flush 的内存，再推进完成状态。上层应按 HIXL 的完成语义使用缓冲，避免把“已提交到网卡”当成“Attention 可以读取”。[Host HCOMM 提交](https://github.com/hicann/hixl/blob/1aa97f0bc64ffcb7cff03d856f0a513437f93200/src/hixl/cs/hcomm_host_channel.cc#L125-L145) · [verbs 工作请求](https://github.com/hicann/hixl/blob/1aa97f0bc64ffcb7cff03d856f0a513437f93200/src/hixl/cs/host_roce/host_roce_verbs.cc#L744-L765) · [HBM 完成处理](https://github.com/hicann/hixl/blob/1aa97f0bc64ffcb7cff03d856f0a513437f93200/src/hixl/cs/host_roce/host_roce_channel.cc#L944-L962) · [Host 内存注册限制](https://github.com/hicann/hixl/blob/1aa97f0bc64ffcb7cff03d856f0a513437f93200/docs/zh/api/cpp/HIXL-interface.md#L814-L820)

## 图 5　同一 server 的独立 ubmem 通道：先映射，再复制传输

两端交换可共享内存的句柄，导入方把对端内存映射到自己的地址空间。图 2 用到了 Host 地址映射，实际传输仍走 Device UB；这里则显式选择 `ubmem` 通道，直接以映射地址执行拷贝。950 文档将此通道限于单 server。D2D 有专门的示例；将 Host 内存用作源，还需满足可导出、导入和设备访问的分配条件。

```mermaid
sequenceDiagram
    participant O as 对端内存所有者
    participant H as 本地 Host 的 UbMemEngine
    participant K as 本地 AI CPU
    participant S as 本地设备流和拷贝引擎
    O-->>H: 导出内存句柄和地址范围
    H->>H: 导入对端内存，建立原地址到本地映射地址的对应关系
    alt enable_aicpu_unfold 为 true
        H->>K: 下发批量任务，包含各项源地址、目的地址和长度
        K->>S: 展开批次，提交 SDMA 拷贝
    else enable_aicpu_unfold 为 false
        H->>S: 逐项调用 aclrtMemcpyAsync
    end
    Note over H,S: READ 从映射地址读入本地 HBM，WRITE 反向
    S-->>H: 同一设备流更新 Host 可查询的完成标志
```

[对端句柄导入和地址映射](https://github.com/hicann/hixl/blob/1aa97f0bc64ffcb7cff03d856f0a513437f93200/src/hixl/cs/ubmem/ubmem_memory.cc#L115-L129) · [Host 逐项拷贝](https://github.com/hicann/hixl/blob/1aa97f0bc64ffcb7cff03d856f0a513437f93200/src/hixl/cs/ubmem/ubmem_engine.cc#L289-L314) · [AI CPU 提交 SDMA](https://github.com/hicann/hixl/blob/1aa97f0bc64ffcb7cff03d856f0a513437f93200/src/ops/hixl_kernel/ubmem_aicpu_kernel.cc#L48-L75)

## 图 6　TENT MemFabric：普通批读写与设备直接访问

这是可单独编译和选择的 Mooncake Transport。普通批量路径接收地址数组、长度数组和一个 READ/WRITE 方向。TENT 调用外部库并查询批次状态。另有使用全局虚拟地址（GVA）的路径；只有直接映射成功时，业务 kernel 才能按映射地址自行访问。图中单列这个分支，因为它会改变 DSA 每层是否需要 Host 提交。

```mermaid
sequenceDiagram
    participant A as 本地应用
    participant T as Host 上的 TENT MemFabric
    participant F as MemFabric 或 HYBM
    participant K as 本地业务 kernel
    participant P as 对端 HBM 或 DDR
    alt 普通批量传输
        A->>T: 提交 D2D 或 RH2D 地址列表
        T->>F: smem_trans_batch_copy 提交方向及各项长度
        F->>P: 经选定协议执行读或写
        T->>F: 用 batch_id 查询执行结果
        F-->>T: 仍在执行、成功或失败
        T-->>A: 返回各项所属批次的状态
    else GVA 批量传输
        A->>T: 使用已发布的 GVA 内存
        T->>F: 导入对端内存，完成映射或连接
        T->>F: Host 工作线程调用 HYBM 批量拷贝
        F-->>T: 拷贝返回，TENT 更新任务状态
    else GVA 直接映射成功
        A->>T: mapRemoteMemory 申请在本设备映射对端区间
        T->>F: 核对 device_sdma、直接可达性及地址连续性
        T-->>A: 映射成功，返回可用状态
        A->>K: 将映射地址交给业务 kernel
        K->>P: 按 kernel 计算出的偏移访问对端内存
        K-->>A: 应用等待相关 kernel 完成，再解除映射
    end
```

直接映射要求 HYBM 报告支持 MTE 直接访问，并能把发布区间映射到相同、连续的设备虚拟地址。网络 GVA 模式下，代码对直接映射请求返回不支持。即使直接映射成功，DSA 的行选择、填热槽和与 Attention 的同步仍由应用实现。对“纯 CPU 远端内存节点”，也必须核对该部署能否注册并发布对应内存、建立所需端点；A5 之间的 HIXL 测试不能替代这个验证。[MemFabric 平台和依赖](https://github.com/kvcache-ai/Mooncake/blob/dadc68a83d7c139e25b0732a8d6fb4ae83965acd/docs/source/design/transfer-engine/transport/memfabric_transport.md) · [常规批量提交](https://github.com/kvcache-ai/Mooncake/blob/dadc68a83d7c139e25b0732a8d6fb4ae83965acd/mooncake-transfer-engine/tent/src/transport/memfabric/memfabric_transport.cpp#L674-L713) · [直接映射条件](https://github.com/kvcache-ai/Mooncake/blob/dadc68a83d7c139e25b0732a8d6fb4ae83965acd/mooncake-transfer-engine/tent/src/transport/memfabric/memfabric_shared_memory.cpp#L455-L501) · [GVA 批量执行](https://github.com/kvcache-ai/Mooncake/blob/dadc68a83d7c139e25b0732a8d6fb4ae83965acd/mooncake-transfer-engine/tent/src/transport/memfabric/memfabric_shared_memory.cpp#L674-L697)

## 对 Decode DSA 的含义

例如，本层需要从 **M 个离散 DDR 地址各读 656 B**。在图 2、3、4 的 `ascend_direct` 路径上，TE 可以一次提交这些地址，每项分别指定 HBM 目标。合并提交省去部分调用开销；远端 DDR 各行仍然分散，数据路径没有要求远端 CPU 把它们打包。图 6 的直接映射则允许在满足映射条件的系统上探索由 DSA kernel 自己读行。两种入口的完成语义也不同：前者查传输请求，后者由应用同步 kernel。

如果需求明确要求“远端 CPU 先把 M 行打包，再把连续缓冲写回来”，Mooncake Store 的 GatherRead 具备该打包逻辑，但当前启用条件仍是 classic TE 的 `rdma` 后端，并要求连续的目标区间。这条路径与 HIXL Device UB、Host RoCE、TENT MemFabric 均需分别判断。本文没有在 950 硬件上验证端到端，具体部署还取决于 CANN/HIXL 版本、双方端点、内存分配方式及拓扑。[Store 启用条件](https://github.com/kvcache-ai/Mooncake/blob/dadc68a83d7c139e25b0732a8d6fb4ae83965acd/mooncake-store/include/client_service.h#L282-L289) · [远端 CPU 打包和发送](https://github.com/kvcache-ai/Mooncake/blob/dadc68a83d7c139e25b0732a8d6fb4ae83965acd/mooncake-store/src/gather_read.cpp#L324-L355)
