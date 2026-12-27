# AI 集群存储网络：KV Cache 与 Checkpoint 推荐论文（2022–2026）

> 整理日期：2026-12-27  
> 视角：**存储网络**——关注 KV cache / checkpoint / 训练数据在 GPU HBM、Host DRAM、本地 SSD、远端存储、内存池之间的传输路径、拥塞、调度与隔离。  
> 收录原则：优先 SIGCOMM / NSDI / FAST / OSDI / ATC / EuroSys / ASPLOS / SC / HPDC 等顶会主会；少量强相关 Workshop（HotStorage、CHEOPS、NAIC）与 arXiv/工业报告单独标注。  
> 开源状态：截至 2026-12-27 通过 GitHub 仓库/描述核实；未列出的表示未见公开代码或未核实。

---

## 0. 先看“问题地图”

### 推理 KV Cache 的四条数据路径

| 路径 | 典型问题 | 对应论文 |
|---|---|---|
| ① GPU HBM ↔ Host DRAM / 本地 SSD（PCIe/CXL） | KV 超容量、换入换出延迟、PCIe 带宽闲置 | Aqua、TurboBus、InfiniGen、Bidaw、SolidAttention、FastServe |
| ② 远端 KV 存储 ↔ Prefill / Decode（RDMA / NVMe-oF / 对象存储） | 存储 NIC 饱和、I/O 延迟、多级缓存命中 | Mooncake、LMCache、DualPath、IMPRESS、AITURBO、3FS、SYMPHONY |
| ③ Prefill → Decode 跨节点 KV 传输（RDMA over compute network） | 大象流、路由碰撞、压缩/解压、网络拥塞 | Mooncake Transfer Engine、KVServe、KVCodec、ARK、Connex |
| ④ 跨请求/跨模型 KV 复用与共享 | 重复传输、缓存淘汰、跨模型兼容 | DroidSpeak、CacheBlend、CacheSlide、IMPRESS、KVCache Cache in the Wild |

### 训练 Checkpoint 的四条数据路径

| 路径 | 典型问题 | 对应论文 |
|---|---|---|
| ① GPU → Host（PCIe / 内存暂存） | 训练停顿、显存占用、同步/异步 | GEMINI、MoEvement、Checkmate、PCcheck |
| ② Host → 共享存储（并行文件系统 / 对象存储 / NVMe） | 写放大、元数据、多路径并行、checkpoint 频率 | ByteCheckpoint、FlowCheck、FastPersist、AdaCheck、3FS、FalconFS、AITURBO |
| ③ 网络内复制/多播（in-network replication） | 额外网络带宽、与训练集合通信竞争 | Checkmate、MonkeyTree（RDMA checkpoint 迁移） |
| ④ 恢复/加载路径（读取 + 重分片） | 恢复时长、并行策略变化、跨集群加载 | ByteCheckpoint、Universal Checkpointing、DataStates-LLM、GEMINI、Check-N-Run |

### 存储网络基础设施

- **分布式文件系统/存储架构**：3FS、FalconFS、AITURBO、Tectonic-Shift、GeminiFS、CETOFS
- **DPU/SmartNIC 卸载与存储传输**：OS2G、Scalio、Presto（NVMe-oF）、CETOFS
- **内存池化 / CXL / scale-up 网络**：MemChannel、Octopus、Tigon、PD3、Aqua、COARSE、CENT
- **存储与训练/推理共网的拥塞与诊断**：STORM、Hawkeye、Aegis、Meta RoCE、Alibaba HPN、Alibaba Stellar

---

## 1. 最值得优先读的 12 篇（Top Picks）

> 如果只读 5 篇：**Mooncake → DualPath → AITURBO → Checkmate → 3FS/FalconFS**。

| # | 论文 | 会议/年份 | 为什么推荐 | 开源 |
|---|---|---|---|---|
| 1 | **Mooncake: Trading More Storage for Less Computation — A KVCache-centric Architecture for Serving LLM Chatbot** | FAST 2025（Best Paper） | KV cache 存储网络的“基准论文”：KVCache-centric 分离架构，Transfer Engine 做 RDMA 传输，Store 池化 CPU/DRAM/SSD/NIC，Kimi 生产验证 | 有：github.com/kvcache-ai/Mooncake |
| 2 | **DualPath: Accelerating Agentic LLM Inference by Harvesting Disaggregated KV-Cache Storage I/O** | SIGCOMM 2026 | 直击存储网络瓶颈：prefill 侧存储 NIC 饱和、decode 侧存储 NIC 空闲；新增 storage→decode→RDMA→prefill 双路径，并避免干扰时延敏感的模型通信 | 未见/未核实 |
| 3 | **AITURBO**（AI 作业云存储系统） | FAST 2026 | 用加速器间高带宽计算 Fabric 承载 AI 存储流量；grouped I/O API；覆盖 checkpoint 读写与 KV-cache 读；华为生产训练集群部署 | 未见（生产系统） |
| 4 | **Checkmate: Zero Performance Overhead Model Checkpointing via Network Gradient Replication** | NSDI 2026 | 用硬件多播把梯度同时复制到 CPU “shadow” 集群，实现每轮 checkpoint 且几乎零训练开销；网络与 checkpoint 结合的代表作 | 有：github.com/hipersys-team/checkmate |
| 5 | **ByteCheckpoint: A Unified Checkpointing System for Large Foundation Model Development** | NSDI 2025 | 并行策略无关的 checkpoint 表示；保存/加载异步；适配多种训练框架与存储后端；工业级 | 有：github.com/ByteDance-Seed/ByteCheckpoint |
| 6 | **FlowCheck: Decoupling Checkpointing and Training of Large-Scale Models** | EuroSys 2025 | 将 checkpoint 与训练解耦，异步落盘，减少训练停顿 | 有：github.com/AlibabaResearch/flowcheck-eurosys25 |
| 7 | **3FS / Fire-Flyer AI-HPC** | SC 2024 + 3FS 开源系统 | DeepSeek 高带宽分布式文件系统，面向 AI 训练/推理的 checkpoint、数据加载与 KV cache；工程完整、社区活跃 | 有：github.com/deepseek-ai/3FS |
| 8 | **FalconFS: Distributed File System for Large-Scale Deep Learning Pipeline** | NSDI 2026 | 无状态客户端、服务端路径解析、混合元数据索引；生产 1 万 NPU 运行一年；小文件与训练吞吐提升显著 | 有：github.com/falcon-infra/falconfs |
| 9 | **MemChannel: Building A CSFQ-Inspired Transport for Switched CXL Memory Pooling** | NSDI 2026 | 面向 switched CXL 内存池的 fabric 拥塞、host-remote DIMM 竞争做端到端带宽管理与拥塞控制；是“内存/存储网络 CC”的新方向 | 未见/未核实 |
| 10 | **KVServe: Service-Aware KV Cache Compression for Communication-Efficient Disaggregated LLM Serving** | SIGCOMM 2026 | 指出 KV 已成为跨网络与存储边界的显式 payload；按服务上下文在线选择压缩策略；PD 分离与 KV 分离场景 | 未见（集成 vLLM） |
| 11 | **IMPRESS: An Importance-Informed Multi-Tier Prefix KV Storage System for LLM Inference** | FAST 2025 | 前缀 KV 落盘后的 I/O 延迟问题；只加载重要 KV，降低 TTFT | 未见/未核实 |
| 12 | **LMCache: An Efficient KV Cache Layer for Enterprise-Scale LLM Inference** | arXiv 2025 | 开源 KV cache 管理层；支持 CPU、本地 SSD、远端存储（Mooncake、InfiniStore、S3、NIXL、GPUDirect Storage 等）；工程落地参考价值高 | 有：github.com/LMCache/LMCache |

---

## 2. 推理 KV Cache 专题

### 2.1 KV Cache 存储与传输系统

| 论文 | 会议/年份 | 核心内容与网络/存储关联 | 开源 |
|---|---|---|---|
| **Mooncake** | FAST 2025 | KVCache-centric 分离架构；Transfer Engine + Mooncake Store；池化 CPU/DRAM/SSD/NIC；RDMA 高带宽传输 | 有：github.com/kvcache-ai/Mooncake |
| **LMCache** | arXiv 2025 | 开源 KV cache 层；多级 offload（GPU→CPU→SSD/远端对象存储）；支持多种传输后端 | 有：github.com/LMCache/LMCache |
| **DualPath** | SIGCOMM 2026 | storage→prefill 与 storage→decode 双路径；利用 compute network RDMA 转发；解决存储 NIC 负载不对称 | 未见/未核实 |
| **SYMPHONY: Enabling Compute-Memory Disaggregation in LLM Serving Systems** | NSDI 2026 | 将计算与 KV cache 存储解耦；advisory prefetch、优先级 KV 管理、与推理框架协同的内存管理 | 未见/未核实 |
| **Aqua: Network-Accelerated Memory Offloading for LLMs in Scale-Up GPU Domains** | ASPLOS 2025 | 在 scale-up GPU 域内通过高速互连做推理状态/KV 的换页与内存卸载，降低 paging 开销 | 未核实 |
| **TurboBus: Pooling PCIe Bandwidth for LLM Workloads via Scale-Up Fabrics** | SIGCOMM 2026 | 跨 co-located 作业池化 PCIe 带宽；通过 relay GPU 借用空闲链路；提升 KV-cache-offloaded 推理与模型加载 | 未见/未核实 |
| **IMPRESS: An Importance-Informed Multi-Tier Prefix KV Storage System** | FAST 2025 | 多级前缀 KV 存储；重要 token 识别；减少磁盘 I/O 与 TTFT | 未见/未核实 |
| **CachedAttention: Cost-Efficient Large Language Model Serving for Multi-turn Conversations with CachedAttention** | ATC 2024 | 面向多轮对话的分层 KV cache（GPU/CPU/SSD）与预取/换出 | 未见/未核实 |
| **Bidaw: Enhancing Key-Value Caching for Interactive LLM Serving via Bidirectional Computation–Storage Awareness** | FAST 2026 | 两级存储（Host DRAM + SSD）KV cache；计算引擎与存储系统双向感知，降低 KV 加载延迟 | 未见/未核实 |
| **SolidAttention: Low-Latency SSD-based Serving on Memory-Constrained PCs** | FAST 2026 | 基于 SSD 的 KV cache 管理；粗粒度块 + 投机预取；更适合端侧，但 I/O 编排可借鉴 | 未见/未核实 |
| **AITURBO** | FAST 2026 | 云存储系统利用 compute fabric 满足 AI 作业带宽；覆盖 checkpoint 与 KV-cache 读 | 未见（生产系统） |
| **3FS / Fire-Flyer AI-HPC** | SC 2024 / 开源 | 高带宽分布式文件系统，可作为远端 KV cache / checkpoint 的存储底座 | 有：github.com/deepseek-ai/3FS |
| **FastServe** | NSDI 2024 | 前驱工作：LLM 推理的 GPU-host 中间状态换入换出与抢占调度 | 未见/未核实 |
| **InfiniGen** | OSDI 2024 | 动态 KV cache 管理/offload（GPU-CPU），KV 换页与预取的经典工作 | 有：github.com/snu-comparch/InfiniGen |

### 2.2 KV Cache 网络传输、压缩与路由优化

| 论文 | 会议/年份 | 核心内容与网络/存储关联 | 开源 |
|---|---|---|---|
| **KVServe: Service-Aware KV Cache Compression for Communication-Efficient Disaggregated LLM Serving** | SIGCOMM 2026 | 统一 KV 压缩策略空间 + 贝叶斯 profiling + 在线控制器；面向 PD 分离/KV 分离，降低跨网络与存储的 KV 字节数 | 未见（集成 vLLM） |
| **KVCodec: Remote KV Cache Reuse with GPU-native Video Codec** | SIGCOMM 2026 | 用 GPU 原生视频编解码压缩远端 KV cache；codec-friendly tensor layout + 流水线 fetcher；带宽受限网络下提升复用 | 未见/未核实 |
| **ARK: Avoiding Routing Collisions for KV Cache Transfer in Disaggregated LLM Inference** | NAIC 2026（SIGCOMM Workshop） | 指出 KV 传输在传统 ECMP/哈希下发生路由碰撞；利用已知 KV 大小/目的做源端口偏移避免碰撞；改善 FCT/TTFT | 未见/未核实 |
| **Connex: Endpoint Mobility Primitives for Dynamic LLM Serving** | SIGCOMM 2026 | 面向弹性推理的 worker 加入/离开/迁移；epoch 路由、显式 handover、credit-based backpressure；保护在途 KV 传输 | 未见/未核实 |
| **DroidSpeak: KV Cache Sharing Across Fine-Tuned Model Variants** | NSDI 2026 | 跨不同微调模型变体的 KV cache 复用；选择性重算少量层 + 加载复用 KV；分布式节点间共享 | 未见/未核实 |
| **CacheBlend: Fast Large Language Model Serving for RAG with Cached Knowledge Fusion** | EuroSys 2025 | RAG 场景下的 KV cache 复用与融合，减少重复 prefill 与 KV 传输 | 有：github.com/LMCache/LMCache |
| **CacheSlide: Unlocking Cross Position-Aware KV Cache Reuse for Accelerating LLM Serving** | FAST 2026 | Agent 工作负载下的位置感知 KV 复用；spill-aware KV 优化 | 未见/未核实 |

### 2.3 KV Cache 负载表征与存储 I/O 策略

| 论文 | 会议/年份 | 核心内容与网络/存储关联 | 开源 |
|---|---|---|---|
| **KVCache Cache in the Wild: Characterizing and Optimizing KVCache Cache at a Large Cloud Provider** | ATC 2025 | 大型云厂商 KV cache 真实负载表征：复用倾斜、复用时间/概率可预测、理想缓存容量适中；指导缓存淘汰与存储分层 | 未见/未核实 |
| **An I/O Characterizing Study of Offloading LLM Models and KV Caches to NVMe SSD** | CHEOPS 2025（EuroSys Workshop） | 表征模型与 KV cache 卸载到 NVMe SSD 的 I/O 模式：大 I/O（约 128 KiB）、读为主；指导 SSD/存储网络设计 | 有（见论文 artifact） |
| **LLM KV-cache: To Restore or To Recompute, That Is the Question** | HotStorage 2026 | 量化“从存储恢复 KV”与“重算 KV”的权衡；提出 I/O-aware KV 管理策略，兼顾吞吐与尾延迟 | 未见/未核实 |

---

## 3. 训练 Checkpoint 专题

### 3.1 网络内 / 近网络 Checkpoint

| 论文 | 会议/年份 | 核心内容与网络/存储关联 | 开源 |
|---|---|---|---|
| **Checkmate: Zero Performance Overhead Model Checkpointing via Network Gradient Replication** | NSDI 2026 | 数据并行训练中梯度已存在于网络；用硬件多播同时把梯度复制到 CPU shadow 集群，由 shadow 维护 checkpoint；每轮 checkpoint 且几乎零训练停顿 | 有：github.com/hipersys-team/checkmate |
| **AITURBO** | FAST 2026 | 利用加速器间 compute fabric 承载 checkpoint 读写，减少对后端存储网络的带宽压力；华为生产部署 | 未见（生产系统） |
| **MonkeyTree: Near-Minimal Congestion for Multi-tenant Training via Migration** | SIGCOMM 2026 | 作业迁移通过 RDMA 上的内存 checkpoint-and-restore 实现；展示 checkpoint 传输与迁移开销 | 未见/未核实 |
| **3FS / Fire-Flyer AI-HPC** | SC 2024 / 开源 | 高带宽并行文件系统，支撑大规模训练的 checkpoint 写入与恢复 | 有：github.com/deepseek-ai/3FS |
| **FalconFS** | NSDI 2026 | 面向 DL pipeline 的分布式文件系统；服务端元数据、无状态客户端；生产万卡/NPU 规模 | 有：github.com/falcon-infra/falconfs |

### 3.2 Checkpoint 存储系统与异步/并行写入

| 论文 | 会议/年份 | 核心内容与网络/存储关联 | 开源 |
|---|---|---|---|
| **ByteCheckpoint: A Unified Checkpointing System for Large Foundation Model Development** | NSDI 2025 | 并行策略无关 checkpoint 表示；保存/加载异步；多训练框架、多存储后端；减少 checkpoint stall | 有：github.com/ByteDance-Seed/ByteCheckpoint |
| **FlowCheck: Decoupling Checkpointing and Training of Large-Scale Models** | EuroSys 2025 | 将 checkpoint 与训练解耦，异步持久化；降低对训练关键路径的干扰 | 有：github.com/AlibabaResearch/flowcheck-eurosys25 |
| **Check-N-Run: a Checkpointing System for Training Deep Learning Recommendation Models** | NSDI 2022 | 生产 DLRM checkpoint：量化/增量/异步；checkpoint 存储系统经典参考 | 未见/未核实 |
| **FastPersist: Accelerating Model Checkpointing in Deep Learning** | arXiv 2024（Microsoft） | NVMe 写优化、写并行、checkpoint 数据路径优化；持久存储写入最高 116× 加速 | 未见/未核实 |
| **AdaCheck: An Adaptive Checkpointing System for Efficient LLM Training with Redundancy Utilization** | FAST 2026 | 利用并行/模型架构/训练迭代间的状态冗余，显著缩小 checkpoint 大小、提升 checkpoint 频率 | 有：github.com/HPDL-Group/Merak |
| **Universal Checkpointing: A Flexible and Efficient Distributed Checkpointing System for Large-Scale DNN Training with Reconfigurable Parallelism** | ATC 2025 | 支持并行度变化后的 checkpoint 重分片/加载；DeepSpeed 生态 | 有：github.com/deepspeedai/DeepSpeed |
| **DataStates-LLM: Lazy Asynchronous Checkpointing for Large Language Models** | HPDC 2024 | 面向 LLM 的惰性异步 checkpoint；可组合状态提供者 | 有：github.com/DataStates/datastates-llm |
| **LowDiff: Efficient Frequent Checkpointing via Low-Cost Differential for High-Performance Distributed Training Systems** | SC 2025 | 差分 checkpoint，降低频繁 checkpoint 的写入量 | 有：github.com/YuchongHu/LowDiff |
| **PCcheck: Persistent Concurrent Checkpointing for ML** | ASPLOS 2025 | 持久化并发 checkpoint，降低 checkpoint 对训练的阻塞 | 有：github.com/eth-easl/pccheck |
| **Just-In-Time Checkpointing: Low Cost Error Recovery from Deep Learning Training Failures** | EuroSys 2024 | 故障后按需重建/恢复，降低频繁 checkpoint 的成本 | 未核实 |
| **GCR: GPU Checkpoint/Restore Made Fast and Lightweight** | FAST 2026 | GPU 级 checkpoint/restore；增量、低开销；面向弹性扩缩与容错 | 未见/未核实 |

### 3.3 内存/近 GPU Checkpoint 与快速恢复

| 论文 | 会议/年份 | 核心内容与网络/存储关联 | 开源 |
|---|---|---|---|
| **GEMINI: Fast Failure Recovery in Distributed Training with In-Memory Checkpoints** | SOSP 2023 | 内存 checkpoint 减少对远端存储的写入；加速故障恢复 | 未核实 |
| **MoEvement: Sparse Checkpointing for Fast and Reliable MoE Training** | NSDI 2026 | 面向 MoE 的稀疏内存 checkpoint；稀疏→稠密转换；局部恢复 | 未见/未核实 |
| **Bamboo / Oobleck / ReCycle** | NSDI 2023 / SOSP 2023 / SOSP 2024 | 弹性/容错训练系统，非存储网络核心，但涉及 checkpoint 与恢复策略 | 有（各自仓库） |

---

## 4. AI 集群存储系统与存储网络基础设施

| 论文 | 会议/年份 | 核心内容与网络/存储关联 | 开源 |
|---|---|---|---|
| **3FS / Fire-Flyer AI-HPC** | SC 2024 / 开源 | 高带宽分布式文件系统；面向 AI 训练/推理；RDMA 网络与 NVMe 存储；checkpoint、数据加载、KV cache 等场景 | 有：github.com/deepseek-ai/3FS |
| **FalconFS: Distributed File System for Large-Scale Deep Learning Pipeline** | NSDI 2026 | 无状态客户端 DFS；服务端路径解析、混合元数据索引、并发请求合并；生产 10,000 NPU 运行一年 | 有：github.com/falcon-infra/falconfs |
| **AITURBO** | FAST 2026 | 云存储利用 compute fabric；grouped I/O API；checkpoint 读写与 KV-cache 读；生产部署 | 未见（生产系统） |
| **Tectonic-Shift: A Composite Storage Fabric for Large-Scale ML Training** | ATC 2023 | 面向大规模 ML 训练的复合存储 Fabric；本地/远端存储分层与数据移动 | 未见 |
| **OS2G: A High-Performance DPU Offloading Architecture for GPU-based Deep Learning with Object Storage** | ASPLOS 2025 | DPU 卸载 GPU 深度学习中的对象存储访问；存储网络与 GPU 数据路径协同 | 未见/未核实 |
| **Scalio: A Scalable Disaggregated Key-Value Store** | OSDI 2025 | DPU-based JBOF；RDMA verbs + NVMe-oF Target Offload；高密度 SSD 扩展 | 未见/未核实 |
| **CETOFS: A High-Performance File System with Host-Server Collaboration for Remote Storage** | FAST 2026 | 面向 disaggregated NVMe SSD / NVMe-over-RDMA 的用户态文件系统；权限检查、并发控制、failure-atomic I/O 卸载到存储服务器 | 未见/未核实 |
| **GeminiFS: A Companion File System for GPUs** | FAST 2025 | GPU 直接访问 NVMe 的文件系统抽象；元数据嵌入、并行控制面、GPU-friendly page cache | 未见/未核实 |
| **Presto: A Match-Action TCP Stack for the Terabit Era** | SIGCOMM 2026 | 可编程 RMT 流水线上的 TCP 栈；支持 NVMe-oF/SPDK 等存储负载；探索存储传输层硬件卸载 | 未核实 |
| **MegaScale-Data: Scaling Dataloader for Multisource Large Foundation Model Training** | EuroSys 2026 | 多源大规模基础模型训练的数据加载系统；存储/网络 I/O 与训练流水线协同 | 未核实 |
| **BLITZSCALE** | OSDI 2025 | Serverless LLM 自动扩缩；模型参数从存储加载的数据面优化 | 未核实 |
| **FuseLink: Enabling Efficient GPU Communication over Multiple NICs** | OSDI 2025 | 多 NIC 聚合 GPU 通信；可用于 KV/模型/checkpoint 的多路径数据移动 | 有：github.com/axio-project/FuseLink |
| **RDMA over Ethernet for Distributed Training at Meta Scale** | SIGCOMM 2024 | 生产 RoCE 训练网络；存储流量与训练流量共网背景参考 | 未见 |
| **Alibaba HPN: A Data Center Network for Large Language Model Training** | SIGCOMM 2024 | LLM 训练专用双平面两层网络；存储/训练网络架构对比参考 | 未见 |
| **Alibaba Stellar: A New Generation RDMA Network for Cloud AI** | SIGCOMM 2025 | 云 AI 的 RDMA 网络；PVDMA、eMTT、RDMA Packet Spray；多租户与存储/训练流量 | 未见 |

---

## 5. 内存池化、CXL 与 Scale-Up 网络

> KV cache 与 checkpoint 的“下一层存储网络”正在从 RDMA 扩展到 CXL/NVLink 内存池；这里也有新的拥塞控制与调度问题。

| 论文 | 会议/年份 | 核心内容与网络/存储关联 | 开源 |
|---|---|---|---|
| **MemChannel: Building A CSFQ-Inspired Transport for Switched CXL Memory Pooling** | NSDI 2026 | switched CXL 内存池的端到端带宽管理与拥塞控制；处理 host-remote DIMM 竞争、in-fabric 拥塞 | 未见/未核实 |
| **Octopus: Enhancing CXL Memory Pods via Sparse Topology** | NSDI 2026 | 稀疏 CXL 拓扑构建内存 pod；权衡 pooling 效率与低延迟通信 | 未见/未核实 |
| **Tigon: A Distributed Database for a CXL Pod** | OSDI 2025 | CXL pod 上的分布式数据库；CXL 原子操作与跨主机一致性 | 未见/未核实 |
| **PD3: Prefetching Data with DPUs for Disaggregated Memory** | NSDI 2026 | DPU 辅助的 disaggregated memory 预取；缩短远端内存访问路径 | 未见/未核实 |
| **DistVS: Large-scale Vector Search with Compute-Memory Disaggregation** | NSDI 2026 | 计算-内存分离的三层存储；RDMA I/O 批处理；向量检索 | 未见/未核实 |
| **Aqua: Network-Accelerated Memory Offloading for LLMs in Scale-Up GPU Domains** | ASPLOS 2025 | scale-up 域内网络加速内存换页；KV/推理状态 offload | 未核实 |
| **COARSE: Enabling Efficient Large-Scale Deep Learning Training with Cache Coherent Disaggregated Memory Systems** | HPCA 2022 | 缓存一致 disaggregated memory 用于大规模 DL 训练 | 未见/未核实 |
| **CENT: PIM Is All You Need: A CXL-Enabled GPU-Free System for Large Language Model Inference** | ASPLOS 2025 | CXL 内存池 + PIM 的 GPU-free LLM 推理 | 有：github.com/Yufeng98/CENT |
| **CXL-PNM: An LPDDR-based CXL-PNM Platform for TCO-efficient Inference of Transformer-based Large Language Models** | HPCA 2024 | CXL-PNM 平台降低 Transformer 推理 TCO | 未见/未核实 |
| **Understanding Contention in GPU Scale-Up Domains** | HotNets 2026 | GPU scale-up 域（NVLink/CXL 等）竞争测量 | 未见/未核实 |

---

## 6. 存储流量与训练/推理流量共网：调度、拥塞与诊断

| 论文 | 会议/年份 | 核心内容与网络/存储关联 | 开源 |
|---|---|---|---|
| **STORM: Enabling Traffic Scheduling for RDMA** | SIGCOMM 2026 | RDMA 共享通信底座同时承载存储 fan-out 与 AI 训练集合通信；NIC 级请求调度（已知请求大小 + QP backlog）；无需应用提示 | 未核实 |
| **Hawkeye: Diagnosing RDMA Network Performance Anomalies with PFC Provenance** | SIGCOMM 2025 | 基于 PFC provenance 的 RDMA 异常诊断；对存储/训练共网中的 PFC 级联拥塞定位很有价值 | 未见/未核实 |
| **Aegis: Contract-Bounded Online Adaptation for Networked Accelerator Clusters** | SIGCOMM 2026 | 加速器集群中存储与延迟敏感 RPC 竞争；基于实时 fabric 遥测的放置与在线适配 | 有：github.com/RuiLi92/Aegis |
| **MonkeyTree: Near-Minimal Congestion for Multi-tenant Training via Migration** | SIGCOMM 2026 | 多租户训练拥塞；通过作业迁移（RDMA 内存 checkpoint/restore）降低拥塞 | 未见/未核实 |
| **Congestion Control for AI Workloads with Message-Level Signaling** | APNet 2025 | 针对逐包负载均衡导致流级信号失真，提出消息级拥塞信号；对存储/推理大消息传输有借鉴 | 未见/未核实 |
| **RDMA over Ethernet for Distributed Training at Meta Scale** | SIGCOMM 2024 | 生产 RoCE 训练网络；存储流量与训练流量共网、PFC/CC 运维经验 | 未见 |
| **Alibaba HPN** | SIGCOMM 2024 | LLM 训练专用网络；存储网络与训练网络分离/协同的架构参考 | 未见 |
| **Alibaba Stellar** | SIGCOMM 2025 | 云 AI RDMA 网络；多租户、虚拟化、Packet Spray；存储与训练共用基础设施 | 未见 |

---

## 7. 按目标选读路线

### 路线 A：做“KV cache 存储网络”
1. **Mooncake**（FAST'25）：先理解 KVCache-centric 架构与 Transfer Engine/Store 分工。
2. **LMCache**（arXiv'25）：看开源 KV cache 层如何做多级 offload 与后端适配。
3. **DualPath**（SIGCOMM'26）：看存储→decode→RDMA→prefill 双路径如何解决存储 NIC 不对称。
4. **AITURBO**（FAST'26）：看云存储如何借用 compute fabric 承载 KV-cache 读。
5. **SYMPHONY**（NSDI'26）+ **IMPRESS**（FAST'25）：看 KV 存储解耦与多级前缀存储。
6. **MemChannel**（NSDI'26）+ **ARK**（NAIC'26）：看内存池网络拥塞控制与 KV 传输路由碰撞。

### 路线 B：做“checkpoint 存储网络”
1. **Checkmate**（NSDI'26）：网络内梯度复制/多播，最贴近“checkpoint + 网络”。
2. **ByteCheckpoint**（NSDI'25）+ **FlowCheck**（EuroSys'25）：checkpoint 存储系统与训练解耦。
3. **3FS**（SC'24）+ **FalconFS**（NSDI'26）+ **AITURBO**（FAST'26）：高带宽分布式存储底座。
4. **FastPersist**（arXiv'24）+ **AdaCheck**（FAST'26）：NVMe 写路径与 checkpoint 体积优化。
5. **GEMINI**（SOSP'23）+ **DataStates-LLM**（HPDC'24）：内存/异步 checkpoint 与快速恢复。
6. **STORM**（SIGCOMM'26）+ **Hawkeye**（SIGCOMM'25）：checkpoint 流量与训练流量共网的调度与诊断。

### 路线 C：做“AI 存储集群网络架构”
1. **3FS** → **FalconFS** → **AITURBO** → **Tectonic-Shift**
2. **OS2G** → **Scalio** → **CETOFS** → **Presto** → **GeminiFS**
3. **MemChannel** → **Octopus** → **PD3** → **Tigon** → **Aqua**

### 路线 D：做“存储与训练共网拥塞控制”
1. **Meta RoCE**（SIGCOMM'24）→ **Alibaba HPN**（SIGCOMM'24）→ **Alibaba Stellar**（SIGCOMM'25）
2. **Hawkeye**（SIGCOMM'25）→ **STORM**（SIGCOMM'26）→ **Aegis**（SIGCOMM'26）
3. **MonkeyTree**（SIGCOMM'26）+ **Checkmate**（NSDI'26）

---

## 8. 开源仓库汇总（已核实）

| 论文/系统 | 仓库 |
|---|---|
| Mooncake | https://github.com/kvcache-ai/Mooncake |
| LMCache / CacheBlend | https://github.com/LMCache/LMCache |
| 3FS | https://github.com/deepseek-ai/3FS |
| FalconFS | https://github.com/falcon-infra/falconfs |
| Checkmate | https://github.com/hipersys-team/checkmate |
| ByteCheckpoint | https://github.com/ByteDance-Seed/ByteCheckpoint |
| FlowCheck | https://github.com/AlibabaResearch/flowcheck-eurosys25 |
| AdaCheck | https://github.com/HPDL-Group/Merak |
| Universal Checkpointing | https://github.com/deepspeedai/DeepSpeed |
| DataStates-LLM | https://github.com/DataStates/datastates-llm |
| LowDiff | https://github.com/YuchongHu/LowDiff |
| PCcheck | https://github.com/eth-easl/pccheck |
| InfiniGen | https://github.com/snu-comparch/InfiniGen |
| FuseLink | https://github.com/axio-project/FuseLink |
| CENT | https://github.com/Yufeng98/CENT |
| Aegis | https://github.com/RuiLi92/Aegis |
| vLLM（推理引擎基础） | https://github.com/vllm-project/vllm |
| vAttention | https://github.com/microsoft/vattention |
| SHADE（数据加载缓存，背景） | https://github.com/rkhan055/SHADE |

---

## 9. 说明与局限

- **2026 年论文**按已公开的会议 program/接收列表收录；部分论文尚未正式出版或仅有 arXiv/技术报告版本。
- **开源状态**基于 2026-12-27 的 GitHub 检索；`未见/未核实` 不等于一定没有代码，很多 artifact 可能托管在 Zenodo、ACM DL、作者主页或高校镜像。
- 本清单是**存储网络视角的主观筛选**，侧重“数据移动路径 + 网络/存储协同”，不是纯模型算法、纯 GPU kernel 或纯文件系统论文的完整列表。
- 更偏“网络拥塞控制/流控/集合通信”的论文仍见主报告：`/home/cc/AI集群拥塞与流控_完整调研报告.md`。
