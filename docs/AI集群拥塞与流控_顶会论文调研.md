# AI 集群网络拥塞控制与流控：顶会论文调研（2022–2026）

> 调研日期：2026-12-26  
> 覆盖会议：SIGCOMM、NSDI、HotNets、SOSP、OSDI、EuroSys、ASPLOS、ATC、MLSys  
> 覆盖年份：2022–2026（2026 年按已公布录用列表收录）  
> 关注主题：AI/ML/LLM 训练与推理集群中的拥塞控制（CC）、流控（PFC/credit/接收端驱动/逐跳反压）、负载均衡与多路径、RDMA/传输层、集合通信与通信调度、在网计算/SmartNIC、遥测与诊断、AI Fabric 架构、光交换/可重构拓扑、拥塞感知调度。  
> 说明：清单以顶会主会论文为主；文末单独列出期刊/arXiv/研讨会中高度相关的补充论文。

---

## 一、研究脉络速览

1. **AI 流量不是传统 DCN 流量的放大版**：同步集合通信（AllReduce/AllToAll）、长流、象流、周期性强、多路径并发、Incast、阶段化（phase）明显。HotNets'22 的《Congestion Control in Machine Learning Clusters》直接指出“公平共享”在 ML 集群未必是理想目标；HotNets'24 的 MLTCP 进一步讨论用 CC 近似集中式流调度；HotNets'26 的 Cross-Phase Blending 则提出按 phase 维护传输状态。
2. **逐包负载均衡（packet spraying）与流级 CC 存在根本冲突**：APNet'25 的 Message-Level Signaling 指出，per-packet LB 会把同一流分散到多条路径，传统基于流的拥塞信号失真；SIGCOMM'26 出现 Odin（All-to-All 下的 CC）、PSN-PATH（多路径 RDMA 遇上有损网络）、CSIG（拥塞信号）等新工作。
3. **无损网络/PFC 的代价被系统性地重新审视**：NSDI'24 的 ACC 重新设计无损以太网 CC；SIGCOMM'25 的 Revisiting RDMA Reliability for Lossy Fabrics 直接挑战“必须无损”的假设；Hawkeye 用 PFC provenance 做异常诊断；Pyrrha、InfiniFlow、Credit-Based Transport 等从流控/信用/虚拟通道角度解决 HoL 阻塞与死锁。
4. **领域专用传输层成为主线**：MLT（NSDI'24）、SIRD（NSDI'25）、Barre（ATC'25）、SwCC（ATC'25）、SGLB（SIGCOMM'25）、Odin/CSIG（SIGCOMM'26）等面向 AI 集群设计传输与 CC，而非直接套用 DCQCN/TIMELY/HPCC。
5. **集合通信与网络协同调度**：Crux、MCCS、Multi-Commodity Flow、SyCCL、ResCCL、Coflow Scheduling、AutoCCL、OptiReduce、FAST、ForestColl、HeteCCL、PReCCL、Theseus、OptCCL 等把集合通信算法、拓扑、路由、任务调度与拥塞规避联合优化。
6. **生产级 Fabric 与可观测性**：Alibaba HPN / Stellar、Meta RoCE、Astral、Falcon、Pegasus、Opus、Connecting 100K+ GPUs 等给出超大规模部署经验；Hawkeye、Holmes、FLARE、Söze、Mycroft、R-Pingmesh、FabricPerf 等强调拥塞/故障根因定位。
7. **光交换/可重构与 scale-up**：Lightwave Fabrics、MixNet、InfiniteHBD、ATOP→ZCube、Harvest、Opus、Photonic Rails、Reconfigurable Torus Fabrics 等通过拓扑重构缓解拥塞；HotNets'26 出现 scale-up 网络专题。

---

## 二、必读推荐（Top 25，按主题挑读）

| # | 论文 | 会议/年份 | 为什么读 |
|---|------|-----------|----------|
| 1 | Alibaba HPN: A Data Center Network for Large Language Model Training | SIGCOMM 2024 | 阿里 LLM 训练专用双平面两层网络，生产部署与拥塞/路由经验 |
| 2 | RDMA over Ethernet for Distributed Training at Meta Scale | SIGCOMM 2024 | Meta 万卡级 RoCE 训练网络：拓扑、路由、拥塞控制与运维 |
| 3 | Alibaba Stellar: A New Generation RDMA Network for Cloud AI | SIGCOMM 2025 | 新一代云 AI RDMA 网络 |
| 4 | Falcon: A Reliable, Low Latency Hardware Transport | SIGCOMM 2025 | Google 硬件传输，支持多 ULP、PFC 与低延迟 |
| 5 | Revisiting RDMA Reliability for Lossy Fabrics | SIGCOMM 2025 | 有损 Fabric 上重新审视 RDMA 可靠性 |
| 6 | Hawkeye: Diagnosing RDMA Network Performance Anomalies with PFC Provenance | SIGCOMM 2025 | PFC 溯源诊断 RDMA 性能异常 |
| 7 | SGLB: Scalable and Robust Global Load Balancing in Commodity AI Clusters | SIGCOMM 2025 | 商用 AI 集群全局负载均衡 |
| 8 | Host Congestion Control | SIGCOMM 2023 | 主机侧拥塞控制，数据中心 CC 的重要转向 |
| 9 | Towards Domain-Specific Network Transport for Distributed DNN Training (MLT) | NSDI 2024 | 面向 DNN 训练的领域专用传输：无序遍历、梯度感知丢弃 |
| 10 | Revisiting Congestion Control for Lossless Ethernet (ACC) | NSDI 2024 | 无损以太网 CC 再设计，针对 HoL/死锁/拥塞扩散 |
| 11 | SIRD: A Sender-Informed, Receiver-Driven Datacenter Transport Protocol | NSDI 2025 | 接收端驱动 + 发送端告知的 DCN 传输 |
| 12 | Pyrrha: Congestion-Root-Based Flow Control to Eliminate Head-of-Line Blocking in Datacenter | NSDI 2025 | 基于拥塞根的流控消除 HoL 阻塞 |
| 13 | Barre: Empowering Simplified and Versatile Programmable Congestion Control in High-Speed AI Clusters | ATC 2025 | 400G AI/HPC 集群可编程 CC，生产部署万卡 |
| 14 | SwCC: Software-Programmable and Per-Packet Congestion Control in RDMA Engine | ATC 2025 | RDMA 引擎内软件可编程逐包 CC |
| 15 | Odin: Rethinking Congestion Control under All-to-All Traffic | SIGCOMM 2026 | All-to-All 流量下的 CC 重思考 |
| 16 | CSIG: Congestion Signaling for Datacenter Transports | SIGCOMM 2026 | 面向数据中心传输的拥塞信号设计 |
| 17 | MonkeyTree: Near-Minimal Congestion for Multi-tenant Training via Migration | SIGCOMM 2026 | 多租户训练通过迁移实现近最小拥塞 |
| 18 | Connecting 100K+ GPUs: Building the Communication Stack for Large-Scale LLM Training | SIGCOMM 2026 | 十万卡级通信栈 |
| 19 | Congestion Control in Machine Learning Clusters | HotNets 2022 | ML 集群 CC 的立场性论文，提出“自适应不公平”等方向 |
| 20 | Congestion Patterns in a Large-scale RDMA Datacenter | IMC 2025（补充） | 大规模 AI 训练 RDMA 集群拥塞实测 |
| 21 | Crux: GPU-Efficient Communication Scheduling for Deep Learning Training | SIGCOMM 2024 | GPU 高效通信调度 |
| 22 | MCCS: A Service-based Approach to Collective Communication for Multi-Tenant Cloud | SIGCOMM 2024 | 多租户云集合通信服务化 |
| 23 | Mycroft: Tracing Dependencies in Collective Communication Towards Reliable LLM Training | SOSP 2025 | 集合通信依赖追踪与可靠性 |
| 24 | SIRD / White-Boxing RDMA with Packet-Granular Software Control | NSDI 2025 | 细粒度软件控制 RDMA |
| 25 | Falcon / Alibaba Stellar / Astral / Pegasus / Opus | SIGCOMM 2025/2026 | AI Fabric 生产系统与演进路线 |

---

## 三、分类论文清单

> 标记说明：★ = 与 AI 集群拥塞/流控高度直接相关；其余为密切相关的基础或支撑工作。  
> 同一论文只归入一个主类，跨主题论文在其他类别中不再重复。

### 3.1 立场、愿景、流量特征与测量

- ★ **Congestion Control in Machine Learning Clusters** — HotNets 2022 — 指出 ML 集群中公平共享未必最优，提出自适应不公平 CC、集合通信感知等方向。
- ★ **Understanding Host Interconnect Congestion** — HotNets 2022 — 主机内互连拥塞问题。
- **Load Balancers Need In-Band Feedback Control** — HotNets 2022 — 负载均衡器需要带内反馈控制。
- ★ **Datacenter Network Deserves Better Traffic Models** — HotNets 2023 — 数据中心流量模型（含 ML 流量）的反思。
- **Harnessing ML For Network Protocol Assessment: A Congestion Control Use Case** — HotNets 2023 — 用 ML 评估网络协议/CC。
- ★ **I've Got 99 Problems But FLOPS Ain't One** — HotNets 2024 — 超大规模 AI 训练集群的网络挑战与研究方向。
- ★ **Approximating Centralized Flow Scheduling with Congestion Control for DNN Training (MLTCP)** — HotNets 2024 — 用 CC 近似集中式流调度。
- ★ **When ML Training Cuts Through Congestion: Just-in-Time Gradient Compression via Packet Trimming** — HotNets 2024 — 拥塞时用包裁剪做即时梯度压缩。
- **Application-Defined Coflow Processors** — HotNets 2024 — 应用定义 Coflow 处理。
- ★ **FlowPulse: Catching Network Failures in ML Clusters** — HotNets 2025 — ML 集群网络故障捕捉。
- ★ **Mitigating Inter-datacenter Incast with a Proxy** — HotNets 2025 — 跨数据中心 Incast 缓解。
- ★ **One to Many: Closing the Bandwidth Gap in AI Datacenters with Scalable Multicast** — HotNets 2025 — 用可扩展组播补齐 AI DC 带宽缺口。
- ★ **Photonic Rails in ML Datacenters** — HotNets 2025 — ML 数据中心光互连轨道架构。
- **JEEVES: The Valet Who Masters the Art of Cross-DC Training Scheduling** — HotNets 2025 — 跨 DC 训练调度。
- **Lost in Translation: The Search for Meaning in Network-Attached AI Accelerator Disaggregation** — HotNets 2025 — 网络附着 AI 加速器解耦。
- ★ **Your network doesn't end at the NIC** — HotNets 2025 — 主机内网络/设备间网络视角。
- ★ **When Light Bends to the Collective Will: A Theory and Vision for Adaptive Photonic Scale-up Domains** — HotNets 2025 — 自适应光子 scale-up 域。
- ★ **Cross-Phase Blending: Why AI Fabrics Need Phase-Aware Transport** — HotNets 2026 — AI Fabric 需要按 phase 索引的传输状态（PICCA）。
- ★ **Collectives Are Network Programs** — HotNets 2026 — 把集合通信视为网络程序。
- ★ **Breaking Temporal Symmetry in Collective Communication Algorithms** — HotNets 2026 — 打破集合通信算法的时间对称性。
- ★ **Scale-up networking: the next frontier for networking research** — HotNets 2026 — scale-up 网络研究前沿。
- ★ **Understanding Contention in GPU Scale-Up Domains** — HotNets 2026 — GPU scale-up 域竞争分析。
- **Programmable Scale-Up Switches for Software-Defined GPU Fabrics** — HotNets 2026 — 可编程 scale-up 交换。
- **What Is Reconfiguration Delay, Really? An End-to-End View of Photonic Switching** — HotNets 2026 — 光子交换重配置延迟。
- **The NIC Needs An Operating System** — HotNets 2026 — NIC 可编程/操作系统化。
- **(Cache) Congestion Control** — HotNets 2026 — 缓存拥塞控制（非传统网络拥塞，但主题相关）。
- **Principles for Internet Congestion Management** — SIGCOMM 2024 — 互联网拥塞管理原则。
- **Towards provably performant congestion control** — NSDI 2024 — 可证明性能的 CC 设计。
- **Congestion Patterns in a Large-scale RDMA Datacenter** — IMC 2025（补充） — 大规模 AI 训练 RDMA 数据中心拥塞实测（非顶会主会，强烈推荐）。

### 3.2 生产系统、AI Fabric 与网络架构

- ★ **Alibaba HPN: A Data Center Network for Large Language Model Training** — SIGCOMM 2024 — 阿里 LLM 训练网络：双平面、两层、单轨/双轨设计，强调无拥塞。
- ★ **RDMA over Ethernet for Distributed Training at Meta Scale** — SIGCOMM 2024 — Meta 生产 RoCE 训练网络：拓扑、路由、CC、运维。
- ★ **Alibaba Stellar: A New Generation RDMA Network for Cloud AI** — SIGCOMM 2025 — 阿里云 AI RDMA 网络。
- ★ **Astral: A Datacenter Infrastructure for Large Language Model Training at Scale** — SIGCOMM 2025 — 腾讯大规模 LLM 训练基础设施。
- ★ **Falcon: A Reliable, Low Latency Hardware Transport** — SIGCOMM 2025 — Google 硬件可靠低延迟传输，支持多 ULP 与 PFC。
- ★ **MixNet: A Runtime Reconfigurable Optical-Electrical Fabric for Distributed Mixture-of-Experts Training** — SIGCOMM 2025 — MoE 训练的光电混合可重构 Fabric。
- ★ **InfiniteHBD: Building Datacenter-Scale High-Bandwidth Domain for LLM with Optical Circuit Switching Transceivers** — SIGCOMM 2025 — 基于 OCS 的 LLM 高带宽域。
- ★ **From ATOP to ZCube: Automated Topology Optimization Pipeline and A Highly Cost-Effective Network Topology for Large Model Training** — SIGCOMM 2025 — 大模型训练拓扑自动优化。
- ★ **Connecting 100K+ GPUs: Building the Communication Stack for Large-Scale LLM Training** — SIGCOMM 2026 — Meta 十万卡级通信栈。
- ★ **Pegasus: A Data Center Network for Bare-Metal AI Cloud** — SIGCOMM 2026 — 裸金属 AI 云数据中心网络。
- ★ **Opus: Photonic Rail-Optimized Fabric in ML Datacenters** — SIGCOMM 2026 — ML DC 光子轨道优化 Fabric。
- ★ **HyNA: Taming Tail Latency in MoE Training with Hybrid Switch Silicon** — SIGCOMM 2026 — 混合交换芯片缓解 MoE 训练尾延迟。
- ★ **Aegis: Contract-Bounded Online Adaptation for Networked Accelerator Clusters** — SIGCOMM 2026 — 网络化加速器集群的契约式在线自适应。
- ★ **FabricPerf: Measuring NIC-less Scale-Up Network through GPU Communication Kernel Profiling** — SIGCOMM 2026 — 无 NIC scale-up 网络性能测量。
- ★ **MegaScale: Scaling Large Language Model Training to More Than 10,000 GPUs** — NSDI 2024 — ByteDance 万卡训练系统与网络诊断。
- ★ **MegaScale-MoE: Large-Scale Communication-Efficient Training of Mixture-of-Experts Models in Production** — EuroSys 2026 — 生产级 MoE 训练通信优化。
- ★ **MegaScale-Infer: Efficient Mixture-of-Experts Model Serving with Disaggregated Expert Parallelism** — SIGCOMM 2025 — MoE 推理解耦专家并行。
- ★ **ByteScale: Communication-Efficient Scaling of LLM Training with a 2048K Context Length on 16384 GPUs** — SIGCOMM 2025 — 长上下文大模型通信扩展。
- ★ **Matryoshka: Realizing Hyperscale Data Center Network Design for the AI Era** — NSDI 2026 — AI 时代超大规模 DCN 设计。
- ★ **Starfish: A Topology-Routing Co-Design for Small-Scale Data Centers** — NSDI 2026 — 小规模 DC 拓扑-路由协同设计。
- ★ **Bifrost: Alibaba's Next-Generation VPC Network with High-Performance Multipath Reliable Transport** — NSDI 2026 — 阿里下一代 VPC 多路径可靠传输。
- ★ **Robust LLM Training Infrastructure at ByteDance** — SOSP 2025 — ByteDance 大模型训练基础设施可靠性。
- ★ **Sailor: Automating Distributed Training over Dynamic, Heterogeneous, and Geo-distributed Clusters** — SOSP 2025 — 动态/异构/地理分布式训练自动化。
- ★ **Heterogeneity at Hyperscale: Characterization and Scheduling of Large Production AI Clusters at Alibaba** — OSDI 2026 — 阿里超大规模 AI 集群异构性刻画与调度。
- **ByteDance Jakiro: Enabling RDMA and TCP over Virtual Private Cloud** — SIGCOMM 2025 — VPC 上 RDMA/TCP 融合。
- ★ **Vela: A Virtualized LLM Training System with GPU Direct RoCE** — ASPLOS 2025 — GPU Direct RoCE 虚拟化 LLM 训练。
- ★ **MSCCL++: Rethinking GPU Communication Abstractions for AI Inference** — ASPLOS 2026 — AI 推理 GPU 通信抽象。
- ★ **Reconfigurable Torus Fabrics for Multi-tenant ML** — ASPLOS 2026 — 多租户 ML 可重构 Torus Fabric。
- ★ **fabric-lib: RDMA Point-to-Point Communication for LLM Systems** — MLSys 2026 — LLM 系统 RDMA 点对点通信库。
- ★ **UCCL-Tran: An Extensible Software Transport Layer for GPU Networking** — OSDI 2026 — 可扩展 GPU 网络软件传输层。
- ★ **UEP: Portable Expert-Parallel Communication** — OSDI 2026 — 可移植专家并行通信。
- ★ **RoCE BALBOA: Service-Enhanced RDMA Offload Engine for Data Center SmartNICs** — OSDI 2026 — SmartNIC 上的 RoCE 卸载引擎。
- ★ **FuseLink: Enabling Efficient GPU Communication over Multiple NICs** — OSDI 2025 — 多 NIC GPU 通信。
- ★ **Handling Network Faults in Distributed AI Training: Failover is Now an Option** — EuroSys 2026 — 分布式 AI 训练网络故障切换。
- ★ **Multipath Collective Communication Beyond Scale-up Networks in GPU Clouds** — EuroSys 2026 — 超出 scale-up 的多路径集合通信。
- **DistTrain: Addressing Model and Data Heterogeneity with Disaggregated Training for Multimodal LLMs** — SIGCOMM 2025 — 多模态 LLM 解耦训练。
- **Software-based Live Migration for RDMA** — SIGCOMM 2025 — RDMA 软件热迁移。
- **Device-Assisted Live Migration of RDMA Devices** — SOSP 2025 — 设备辅助 RDMA 热迁移。
- **Practical and Scalable RDMA Connection Sharing for HPC Workload** — EuroSys 2026 — RDMA 连接共享。
- **LCMP: Distributed Long-Haul Cost-Aware Multi-Path Routing for Inter-Datacenter RDMA Networks** — EuroSys 2026 — 跨 DC RDMA 多路径路由。
- **Di-PS: System-Algorithm Co-Design for Asynchronous and Heterogeneous Cross-cluster LLM Training at Scale** — NSDI 2026 — 跨集群异步异构 LLM 训练。
- **Attack of the Bubbles: Straggler-Resilient Pipeline Parallelism for Large Model Training** — NSDI 2026 — 长尾/straggler 弹性流水线并行。
- **SkeletonHunter: Diagnosing and Localizing Network Failures in Containerized Large Model Training** — SIGCOMM 2025 — 容器化大模型训练网络故障定位。
- **GeDES: GPU-Driven Discrete Event Network Simulator** — EuroSys 2026 — GPU 驱动的离散事件网络仿真。
- **Supercharging Packet-level Network Simulation of Large Model Training via Memoization and Fast-Forwarding** — NSDI 2026 — 大模型训练包级仿真加速。
- **Enabling AI Network Cross-Layer Design and Operations with Arcadia: A Simulation Platform at Scale** — NSDI 2026 — AI 网络跨层设计与仿真平台。
- **DistDPU: A Disaggregated DPU Architecture for High-Performance and Cost-Efficient AI Clouds** — SIGCOMM 2026 — 面向 AI 云的解耦 DPU 架构。
- **TurboBus: Pooling PCIe Bandwidth for LLM Workloads via Scale-Up Fabrics** — SIGCOMM 2026 — scale-up Fabric 汇聚 PCIe 带宽。
- **Efficient and Flexible Datapaths for Fine-Grained Rack-Scale Interconnects with Elastic QP** — SIGCOMM 2026 — 机架级互连 Elastic QP。
- **Design and Operation of Shared Machine Learning Clusters on Campus** — ASPLOS 2025 — 校园共享 ML 集群设计与运行。
- **Understanding Stragglers in Large Model Training Using What-if Analysis** — OSDI 2025 — 大模型训练长尾根因 what-if 分析。
- **TrainMover: An Interruption-Resilient Runtime for ML Training** — OSDI 2026 — ML 训练中断弹性运行时。
- **StreamEP: Straggler-Tolerant MoE Decoding without Communication Barriers** — SOSP 2026 — 容忍 straggler 的 MoE 解码。
- **TensorHub: Scalable and Elastic Weight Transfer for LLM RL Training** — SOSP 2026 — LLM RL 训练权重传输。
- **A Few GPUs, A Whole Lotta Scale: Faithful LLM Training Emulation with CrystalLLM** — SOSP 2026 — LLM 训练高保真仿真。

### 3.3 拥塞控制算法（CC）

- ★ **PowerTCP: Pushing the Performance Limits of Datacenter Networks** — NSDI 2022 — 用接收端窗口/信用推高 DCN 性能。
- **Bolt: Sub-RTT Congestion Control for Ultra-Low Latency** — NSDI 2023 — 亚 RTT 拥塞控制。
- **Poseidon: ... INT-based CC** — NSDI 2023 — 利用带内遥测解决 CC 盲区（NSDI'23）。
- ★ **Host Congestion Control** — SIGCOMM 2023 — 主机侧 CC，减少网络内排队与开销。
- ★ **Revisiting Congestion Control for Lossless Ethernet (ACC)** — NSDI 2024 — ACK 驱动无损以太网 CC，处理拥塞扩散、HoL、死锁。
- ★ **Harmony: A Congestion-free Datacenter Architecture** — NSDI 2024 — 有界排队、无拥塞丢包的 DCN 架构。
- ★ **PPT: A Pragmatic Transport for Datacenters** — SIGCOMM 2024 — 实用数据中心传输。
- **Keeping an Eye on Congestion Control in the Wild with Nebby** — SIGCOMM 2024 — 现网 CC 监测/识别。
- **CCAnalyzer: An Efficient and Nearly-Passive Congestion Control Classifier** — SIGCOMM 2024 — CC 分类器。
- ★ **Towards provably performant congestion control** — NSDI 2024 — 可证明性能的 CC。
- **Astraea: Towards Fair and Efficient Learning-based Congestion Control** — EuroSys 2024 — 学习型 CC 的公平与效率。
- ★ **Mutant: Learning Congestion Control from Existing Protocols via Online Reinforcement Learning** — NSDI 2025 — 在线 RL 学习 CC。
- ★ **SIRD: A Sender-Informed, Receiver-Driven Datacenter Transport Protocol** — NSDI 2025 — 接收端驱动、发送端告知的 DCN 传输。
- ★ **Pyrrha: Congestion-Root-Based Flow Control to Eliminate Head-of-Line Blocking in Datacenter** — NSDI 2025 — 基于拥塞根的流控。
- ★ **White-Boxing RDMA with Packet-Granular Software Control** — NSDI 2025 — 包粒度软件可控 RDMA。
- ★ **Fork: A Dual Congestion Control Loop for Small and Large Flows in Datacenters** — EuroSys 2025 — 大小流双 CC 环。
- ★ **Enabling Virtual Priority in Data Center Congestion Control** — EuroSys 2025 — DCN CC 虚拟优先级。
- **Introspective Congestion Control for Consistent High Performance** — EuroSys 2025 — 内省式 CC。
- **Achieving Fairness Generalizability for Learning-based Congestion Control with Jury** — EuroSys 2025 — 学习型 CC 公平泛化。
- **Marlin: Enabling High-Throughput Congestion Control Testing in Large-Scale Networks** — EuroSys 2025 — 大规模 CC 测试。
- ★ **Barre: Empowering Simplified and Versatile Programmable Congestion Control in High-Speed AI Clusters** — ATC 2025 — 400G AI/HPC 集群可编程 CC，已部署万卡。
- ★ **SwCC: Software-Programmable and Per-Packet Congestion Control in RDMA Engine** — ATC 2025 — RDMA 引擎内软件可编程逐包 CC。
- **CClinguist: An Expert-Free Framework for Future-Compatible Congestion Control Algorithm Identification** — SIGCOMM 2025 — CC 算法识别。
- ★ **OSCAR: O(1)-Step Convergence and Readily-deployable Congestion Control** — NSDI 2026 — O(1) 步收敛、易部署的 DCN CC（Outstanding Paper）。
- ★ **CCC: Re-architecting Delay-based Congestion Control in Datacenter Networks** — NSDI 2026 — 重构时延型 DCN CC（拥塞信息推断 CiD 问题）。
- ★ **FRCC: Towards Provably Fair and Robust Congestion Control** — NSDI 2026 — 可证明公平且鲁棒的 CC。
- ★ **PolicyCache: Intra-flow Learning in Congestion Control** — NSDI 2026 — 流内学习 CC 策略缓存。
- **CCEval: Accurately and Confidently Evaluating Performance Metrics of Congestion Control Algorithms for Datacenter Networks** — NSDI 2026 — DCN CC 指标评估。
- **Mortise: Auto-tuning Congestion Control to Optimize QoE via Network-Aware Parameter Optimization** — NSDI 2026 — CC 参数自动调优。
- **Managing Congestion Control Heterogeneity on the Internet with Approximate Performance Isolation** — NSDI 2026 — 异构 CC 共存与隔离。
- ★ **BURST: Seeking High-performance, Interoperability and Scalability in Soft-RDMA** — NSDI 2026 — 软 RDMA 高性能/互操作/可扩展。
- ★ **Canopy: Property-Driven Learning for Congestion Control** — EuroSys 2026 — 属性驱动的学习型 CC。
- **Learn-to-Probe: Achieving Signal Distinguishability in Learning-based Congestion Control** — EuroSys 2026 — 学习型 CC 信号可区分性。
- ★ **Odin: Rethinking Congestion Control under All-to-All Traffic** — SIGCOMM 2026 — All-to-All 流量下的 CC。
- ★ **CSIG: Congestion Signaling for Datacenter Transports** — SIGCOMM 2026 — 面向 DCN 传输的拥塞信号。
- ★ **Queueless and Dropless Rate Control** — SIGCOMM 2026 — 无队列、无丢包的速率控制。
- **Improving Evaluation of Heterogenous Congestion Control Algorithm Interactions** — SIGCOMM 2026 — 异构 CC 交互评估。
- **Credit-Guided Congestion Control on Wafer-Scale On-Chip Networks for Molecular Dynamics** — SIGCOMM 2026 — 晶圆级片上网络信用引导 CC。
- **Forewarned is Forearmed: A Responsive Congestion Control with Non-intrusive Uplink Dynamics Capture** — SIGCOMM 2026 — 响应式 CC（上行动态捕捉）。
- **Starvation in End-to-End Congestion Control** — SIGCOMM 2022 — 端到端 CC 的饥饿问题。
- **Elasticity Detection: A Building Block for Internet Congestion Control** — SIGCOMM 2022 — 弹性检测。
- **PLB: Congestion Signals are Simple and Effective for Network Load Balancing** — SIGCOMM 2022 — 拥塞信号用于负载均衡。
- **dcPIM: Near-Optimal Proactive Datacenter Transport** — SIGCOMM 2022 — 主动式数据中心传输。
- **Backpressure Flow Control** — NSDI 2022 — 逐跳反压流控。
- **RDC: Energy-Efficient Data Center Network Congestion Relief with Topological Reconfigurability at the Edge** — NSDI 2022 — 拓扑可重构缓解拥塞。
- **Pudica: Toward Near-Zero Queuing Delay in Congestion Control for Cloud Gaming** — NSDI 2024 — 近零排队时延 CC（非 AI，但方法相关）。

### 3.4 流控、PFC、无损网络、缓冲与可靠性

- ★ **Backpressure Flow Control** — NSDI 2022 — 逐跳反压流控（也见 3.3，此处强调流控）。
- ★ **Reverie: Low Pass Filter-Based Switch Buffer Sharing for Datacenters with RDMA and TCP Traffic** — NSDI 2024 — RDMA/TCP 混合缓冲共享。
- ★ **Credence: Augmenting Datacenter Switch Buffer Sharing with ML Predictions** — NSDI 2024 — ML 预测辅助交换机缓冲共享。
- ★ **Harmonic: Hardware-assisted RDMA Performance Isolation for Public Clouds** — NSDI 2024 — 硬件辅助 RDMA 性能隔离。
- ★ **Masking Corruption Packet Losses in Datacenter Networks with Link-local Retransmission** — SIGCOMM 2023 — 链路本地重传掩盖丢包。
- **Augmented Queue: A Scalable In-Network Abstraction for Data Center Network Sharing** — SIGCOMM 2023 — 增强队列实现 DCN 共享。
- ★ **Fast, Scalable, and Accurate Rate Limiter for RDMA NICs** — SIGCOMM 2024 — RDMA NIC 快速可扩展限速器。
- ★ **Revisiting RDMA Reliability for Lossy Fabrics** — SIGCOMM 2025 — 有损 Fabric 上的 RDMA 可靠性再设计。
- ★ **Hawkeye: Diagnosing RDMA Network Performance Anomalies with PFC Provenance** — SIGCOMM 2025 — PFC 溯源诊断。
- ★ **Unlocking Superior Performance in Reconfigurable Data Center Networks with Credit-Based Transport** — SIGCOMM 2025 — 可重构 DCN 的信用制传输。
- ★ **Orderlock: A New Type of Deadlock and its Implications on High Performance Network Protocol Design** — SIGCOMM 2025 — 新型死锁与高性能网络协议设计。
- ★ **InfiniFlow: Decoupling Virtual Channel Scalability from Buffer Requirements in Lossless Datacenter Networks** — SIGCOMM 2026 — 无损 DCN 虚拟通道可扩展性与缓冲解耦。
- ★ **PSN-PATH: When Multipath RDMA Meets Lossy Networks** — SIGCOMM 2026 — 多路径 RDMA 在有损网络中的问题。
- **OBM: Optimal Shared Packet Buffer Management in Switches** — SIGCOMM 2026 — 交换机共享包缓冲管理。
- ★ **STORM: Enabling Traffic Scheduling for RDMA** — SIGCOMM 2026 — RDMA 流量调度。
- ★ **FlexPass: A Case for Flexible Credit-based Transport for Datacenter Networks** — EuroSys 2023 — 灵活信用制 DCN 传输。
- **Saba: Rethinking Datacenter Network Allocation from Application's Perspective** — EuroSys 2023 — 应用视角 DCN 分配。
- ★ **Comprehensive Deadlock Prevention for GPU Collective Communication** — EuroSys 2025 — GPU 集合通信死锁预防。
- **Occamy: A Preemptive Buffer Management for On-chip Shared-memory Switches** — EuroSys 2025 — 片上共享内存交换机抢占式缓冲管理。
- ★ **REPS: Recycled Entropy Packet Spraying for Adaptive Load Balancing and Failure Mitigation** — EuroSys 2026 — 回收熵包喷洒实现自适应 LB 与故障缓解。
- ★ **Enabling Packet Spraying over Commodity RNICs with In-Network Support** — EuroSys 2026 — 商用 RNIC 上借助网络支持实现包喷洒。
- ★ **FLB: Fine-grained Load Balancing for Lossless Datacenter Networks** — ATC 2025 — 无损 DCN 细粒度负载均衡。
- **A2TP: Aggregator-aware In-network Aggregation for Multi-tenant Learning** — EuroSys 2023 — 多租户学习在网聚合。
- **MTP: Transport for In-Network Computing** — NSDI 2025 — 在网计算传输。

### 3.5 负载均衡、多路径与路由

- ★ **Network Load Balancing with In-network Reordering Support for RDMA** — SIGCOMM 2023 — 网络内重排序支持 RDMA 负载均衡。
- ★ **Halflife: An Adaptive Flowlet-based Load Balancer with Fading Timeout in DCNs** — EuroSys 2024 — 自适应 flowlet LB。
- ★ **SGLB: Scalable and Robust Global Load Balancing in Commodity AI Clusters** — SIGCOMM 2025 — 商用 AI 集群全局 LB。
- ★ **FLB: Fine-grained Load Balancing for Lossless Datacenter Networks** — ATC 2025 — 无损 DCN 细粒度 LB。
- ★ **REPS: Recycled Entropy Packet Spraying for Adaptive Load Balancing and Failure Mitigation** — EuroSys 2026 — 包喷洒 LB 与故障缓解。
- ★ **Enabling Packet Spraying over Commodity RNICs with In-Network Support** — EuroSys 2026 — 商用 RNIC 包喷洒。
- ★ **Uniform-Cost Multi-Path Routing for Reconfigurable Data Center Networks** — SIGCOMM 2024 — 可重构 DCN 均匀代价多路径路由。
- ★ **Bifrost: Alibaba's Next-Generation VPC Network with High-Performance Multipath Reliable Transport** — NSDI 2026 — 多路径可靠传输。
- ★ **Capybara: Dynamic Load Balancing with Microsecond-Scale TCP Migration** — SIGCOMM 2026 — 微秒级 TCP 迁移动态 LB。
- **OmniPath Ping: Active Network Measurement in the Era of Packet Spraying** — SIGCOMM 2026 — 包喷洒时代的主动测量。
- ★ **PSN-PATH: When Multipath RDMA Meets Lossy Networks** — SIGCOMM 2026 — 多路径 RDMA 有损网络。
- ★ **STORM: Enabling Traffic Scheduling for RDMA** — SIGCOMM 2026 — RDMA 流量调度。
- **ParaLet: Network Load Balancing with Parallel Flowlets for AI Training Clusters** — NAIC 2024（SIGCOMM Workshop） — AI 训练集群并行 flowlet LB。
- **LAPS: Joint Load Balancing and Congestion Control on Unequal-cost Multi-path Data Center Networks** — NAIC 2025（SIGCOMM Workshop） — 非等代价多路径联合 LB+CC。
- **Ethereal: Divide and Conquer Network Load Balancing in Large-Scale Distributed Training** — arXiv 2024（补充） — 反对必须包喷洒，提出单路径流分割 LB。
- **Hopper: Congestion-Aware Path Selection for Load Balancing in AI Clusters** — arXiv 2025（补充） — 主机侧 RDMA 拥塞感知选路。
- **Making Congestion Control Robust to Per-Packet Load Balancing in Datacenters** — arXiv 2025（补充） — 逐包 LB 导致的 CC 吞吐坍塌建模与修复。
- **Load Balancing for AI Training Workloads** — arXiv 2025（补充） — AI 训练 LB 分析。
- **Hopper / Ethereal / LAPS / ParaLet** 也见文末补充。

### 3.6 集合通信、通信调度与拥塞规避

- **TACCL: Guiding Collective Algorithm Synthesis using Communication Sketches** — NSDI 2023 — 拓扑感知集合算法合成。
- **SYNDICATE: Better Together: Jointly Optimizing ML Collective Scheduling and Execution Planning** — NSDI 2023 — 集合调度与执行计划联合优化。
- **TopoOpt: Co-optimizing Network Topology and Parallelization Strategy for Distributed Training Jobs** — NSDI 2023 — 拓扑与并行策略协同优化。
- **Swing: Short-cutting Rings for Higher Bandwidth Allreduce** — NSDI 2024 — 环形 AllReduce 捷径。
- ★ **Towards Domain-Specific Network Transport for Distributed DNN Training (MLT)** — NSDI 2024 — 面向 DNN 训练的传输（无序遍历、梯度感知队列/丢弃、渐进恢复）。
- ★ **Crux: GPU-Efficient Communication Scheduling for Deep Learning Training** — SIGCOMM 2024 — GPU 高效通信调度。
- ★ **MCCS: A Service-based Approach to Collective Communication for Multi-Tenant Cloud** — SIGCOMM 2024 — 多租户云集合通信服务。
- ★ **Rethinking Machine Learning Collective Communication as a Multi-Commodity Flow Problem** — SIGCOMM 2024 — 集合通信建模为多商品流。
- **Accelerating Model Training in Multi-cluster Environments with Consumer-grade GPUs** — SIGCOMM 2024 — 多集群消费级 GPU 训练。
- ★ **SyCCL: Exploiting Symmetry for Efficient Collective Communication Scheduling** — SIGCOMM 2025 — 利用对称性调度集合通信。
- ★ **ResCCL: Resource-Efficient Scheduling for Collective Communication** — SIGCOMM 2025 — 资源高效集合通信调度。
- ★ **Coflow Scheduling for LLM Training** — SIGCOMM 2025 — LLM 训练 Coflow 调度。
- ★ **AutoCCL: Automated Collective Communication Tuning for Accelerating Distributed and Parallel DNN Training** — NSDI 2025 — 自动集合通信调优。
- ★ **OptiReduce: Resilient and Tail-Optimal AllReduce for Distributed Deep Learning in the Cloud** — NSDI 2025 — 弹性、尾延迟最优 AllReduce。
- **Efficient Direct-Connect Topologies for Collective Communications** — NSDI 2025 — 直连拓扑集合通信。
- ★ **FAST: An Efficient Scheduler for All-to-All GPU Communication** — NSDI 2026 — All-to-All GPU 通信调度（含 MoE、两层异构 Fabric、Incast）。
- ★ **ForestColl: Throughput-Optimal Collective Communications on Heterogeneous Network Fabrics** — NSDI 2026 — 异构网络 Fabric 吞吐最优集合通信。
- ★ **HeteCCL: Synthesizing Near-Optimal Collective Communication Schedules for Heterogeneous GPU Clusters** — NSDI 2026 — 异构 GPU 集群近最优集合调度。
- ★ **Multipath Collective Communication Beyond Scale-up Networks in GPU Clouds** — EuroSys 2026 — GPU 云多路径集合通信。
- ★ **Efficient and Adaptable Overlapping for Computation and Communication via Signaling and Reordering** — EuroSys 2026 — 计算通信重叠。
- ★ **MegaScale-MoE: Large-Scale Communication-Efficient Training of Mixture-of-Experts Models in Production** — EuroSys 2026 — 生产级 MoE 通信。
- **Comprehensive Deadlock Prevention for GPU Collective Communication** — EuroSys 2025 — GPU 集合通信死锁预防。
- **Concerto: Automatic Communication Optimization and Scheduling for Large-Scale Deep Learning** — ASPLOS 2025 — 大规模深度学习通信自动优化与调度。
- **TCCL: Discovering Better Communication Paths for PCIe GPU Clusters** — ASPLOS 2024 — PCIe GPU 集群集合通信路径发现。
- **Centauri: Enabling Efficient Scheduling for Communication-Computation Overlap in Large Model Training via Communication Partitioning** — ASPLOS 2024 — 通信切分实现重叠调度。
- **T3: Transparent Tracking & Triggering for Fine-grained Overlap of Compute & Collectives** — ASPLOS 2024 — 计算与集合细粒度重叠。
- **Training Job Placement in Clusters with Statistical In-Network Aggregation** — ASPLOS 2024 — 统计在网聚合下的训练作业放置。
- **MSCCL++: Rethinking GPU Communication Abstractions for AI Inference** — ASPLOS 2026 — 推理 GPU 通信抽象。
- **fabric-lib: RDMA Point-to-Point Communication for LLM Systems** — MLSys 2026 — LLM RDMA 点对点通信库。
- **FarSkip-Collective: Unhobbling Blocking Communication in Mixture of Experts Models** — MLSys 2026 — MoE 阻塞通信优化。
- **TokenWeave: Efficient Compute-Communication Overlap for Distributed LLM Inference** — MLSys 2026 — 分布式 LLM 推理计算通信重叠。
- **NEST: Network- and Memory-Aware Device Placement for Distributed Deep Learning** — MLSys 2026 — 网络与内存感知设备放置。
- **COMET: Fine-grained Computation-communication Overlapping for Mixture-of-Experts** — MLSys 2025 — MoE 细粒度计算通信重叠。
- **TileLink: Generating Efficient Compute-Communication Overlapping Kernels using Tile-Centric Primitives** — MLSys 2025 — 计算通信重叠 kernel 生成。
- **ACCL+: An FPGA-Based Collective Engine for Distributed Applications** — OSDI 2024 — FPGA 集合通信引擎。
- **FuseLink: Enabling Efficient GPU Communication over Multiple NICs** — OSDI 2025 — 多 NIC GPU 通信。
- **UEP: Portable Expert-Parallel Communication** — OSDI 2026 — 可移植专家并行通信。
- **Syncopate: Efficient Multi-GPU AI Kernels via Automatic Chunk-Centric Compute-Communication Overlap** — OSDI 2026 — 自动分块计算通信重叠。
- ★ **Mycroft: Tracing Dependencies in Collective Communication Towards Reliable LLM Training** — SOSP 2025 — 集合通信依赖追踪。
- **Mercury: Unlocking Multi-GPU Operator Optimization for LLMs via Remote Memory Scheduling** — SOSP 2025 — 远程内存调度优化多 GPU 算子。
- ★ **PReCCL: Performant and Resilient Collective Communication via Integrated Inband Telemetry and Workload Reallocation** — SIGCOMM 2026 — 带内遥测 + 负载重分配实现弹性集合通信。
- ★ **Theseus: Runtime-Adaptive GPU Collective Communication with Hot-Swappable Schedules** — SIGCOMM 2026 — 运行时自适应、可热切换集合调度。
- ★ **OptCCL: Scalable Synthesis of Optimal Collective Communication Algorithms** — SIGCOMM 2026 — 最优集合通信算法合成。
- ★ **ZipCCL: Efficient Lossless Data Compression of Communication Collectives for Accelerating LLM Training** — SIGCOMM 2026 — 集合通信无损压缩。
- ★ **DynamiQ: Accelerating Gradient Synchronization using Compressed Multi-hop All-reduce** — SIGCOMM 2026 — 压缩多跳 AllReduce。
- ★ **Trivance: Latency-Optimal AllReduce by Shortcutting Multiport Networks** — SIGCOMM 2026 — 多端口网络捷径 AllReduce。
- ★ **UBEP: Re-architecting Expert Parallelism Communication Library for Production Superpods** — SIGCOMM 2026 — 生产 Superpod 专家并行通信库。
- ★ **EPIC: Abstraction and Polymorphism of In-Network Collectives on Ethernet** — SIGCOMM 2026 — 以太网在网集合通信抽象。
- ★ **Balancing and Beyond: Communication-Centric Optimizations in Expert Parallelism** — SIGCOMM 2026 — 专家并行通信优化。
- ★ **LEVELLER: Fair Communication Scheduling via Progress-Rate Awareness in Multi-Tenant Training Clusters** — SIGCOMM 2026 — 多租户训练公平通信调度。
- ★ **MonkeyTree: Near-Minimal Congestion for Multi-tenant Training via Migration** — SIGCOMM 2026 — 多租户训练迁移降拥塞。
- ★ **HyNA: Taming Tail Latency in MoE Training with Hybrid Switch Silicon** — SIGCOMM 2026 — 混合交换芯片缓解 MoE 尾延迟。
- ★ **Turbo: Efficiently Serving Long-Context Large Language Models with In-Network Aggregation** — SIGCOMM 2026 — 在网聚合服务长上下文 LLM。
- ★ **Harvest: Adaptive Photonic Switching Schedules for Collective Communication in Scale-up Domains** — SIGCOMM 2026 — scale-up 域集合通信光子交换调度。
- **Collectives Are Network Programs** — HotNets 2026 — 集合通信即网络程序。
- **Breaking Temporal Symmetry in Collective Communication Algorithms** — HotNets 2026 — 集合通信时间对称性。
- **One to Many: Closing the Bandwidth Gap in AI Datacenters with Scalable Multicast** — HotNets 2025 — 可扩展组播。
- **A2TP: Aggregator-aware In-network Aggregation for Multi-tenant Learning** — EuroSys 2023 — 多租户在网聚合。
- **Accelerating Collective Communication in Data Parallel Training across Deep Learning Frameworks** — NSDI 2022 — 跨框架数据并行集合通信加速。

### 3.7 在网计算、SmartNIC 与可编程数据面

- **NetRPC: Enabling In-Network Computation in Remote Procedure Calls** — NSDI 2023 — RPC 在网计算。
- **ExoPlane: An Operating System for On-Rack Switch Resource Augmentation** — NSDI 2023 — 机架交换机资源增强。
- **Horus: Granular In-Network Task Scheduler for Cloud Datacenters** — NSDI 2024 — 细粒度在网任务调度。
- **SwitchVM: Multitenant In-Network Acceleration with SwitchVM** — NSDI 2024 — 多租户在网加速。
- **ClickINC: In-network Computing as a Service in Heterogeneous Programmable Data-center Networks** — SIGCOMM 2023 — 在网计算服务化。
- **Direct Telemetry Access** — SIGCOMM 2023 — 直接遥测访问。
- **OmniWindow: A General and Efficient Window Mechanism Framework for Network Telemetry** — SIGCOMM 2023 — 通用窗口遥测框架。
- **MTP: Transport for In-Network Computing** — NSDI 2025 — 在网计算传输。
- **Unlocking ECMP Programmability for Precise Traffic Control** — NSDI 2025 — 可编程 ECMP 精确流量控制。
- **Enabling Portable and High-Performance SmartNIC Programs with Alkali** — NSDI 2025 — 可移植高性能 SmartNIC 程序。
- **Conspirator: SmartNIC-Aided Control Plane for Distributed ML Workloads** — ATC 2024 — SmartNIC 辅助分布式 ML 控制面。
- ★ **Barre: Empowering Simplified and Versatile Programmable Congestion Control in High-Speed AI Clusters** — ATC 2025 — 基于 BlueField-3 SmartNIC 的可编程 CC。
- ★ **SwCC: Software-Programmable and Per-Packet Congestion Control in RDMA Engine** — ATC 2025 — RDMA 引擎逐包 CC。
- **Nezha: SmartNIC-based Virtual Switch Load Sharing** — SIGCOMM 2025 — SmartNIC 虚拟交换负载分担。
- **CEIO: A Cache-Efficient Network I/O Architecture for NIC-CPU Data Paths** — SIGCOMM 2025 — NIC-CPU 数据通路缓存高效 I/O。
- **Albatross: A Containerized Cloud Gateway Platform with FPGA-accelerated Packet-level Load Balancing** — SIGCOMM 2025 — FPGA 包级负载均衡网关。
- **Pegasus: A Universal Framework for Scalable Deep Learning Inference on the Dataplane** — SIGCOMM 2025 — 数据面深度学习推理。
- **Spillway: Orchestrating DPU and Host into a Unified vSwitching Fabric** — SIGCOMM 2026 — DPU+主机统一 vSwitch。
- **RoCE BALBOA: Service-Enhanced RDMA Offload Engine for Data Center SmartNICs** — OSDI 2026 — SmartNIC RoCE 卸载。
- **FARLock: Asymmetric RDMA Locking Made Fair** — OSDI 2026 — 非对称 RDMA 锁公平性。
- **Tai Chi: A General High-Efficiency Scheduling Framework for SmartNICs in Hyperscale Clouds** — SOSP 2025 — 超大规模云 SmartNIC 调度。
- **Gigaflow: Pipeline-Aware Sub-Traversal Caching for Modern SmartNICs** — ASPLOS 2025 — SmartNIC 流水线缓存。
- **Wave: Offloading Resource Management to SmartNIC Cores** — ASPLOS 2025 — 资源管理卸载到 SmartNIC。
- **TNIC: A Trusted NIC Architecture** — ASPLOS 2025 — 可信 NIC 架构。
- **SG-IOV: Socket-Granular I/O Virtualization for SmartNIC-Based Container Networks** — ASPLOS 2026 — SmartNIC 容器网络 socket 粒度 I/O 虚拟化。
- **Disentangling the Dual Role of NIC Receive Rings** — OSDI 2025 — NIC 接收环双重角色。
- **CoPilotIO: CPU as a Co-Pilot for GPU I/O to Free GPU Compute** — OSDI 2026 — CPU 辅助 GPU I/O。
- **FpgaNIC: An FPGA-based Versatile 100Gb SmartNIC for GPUs** — ATC 2022 — GPU 用 FPGA SmartNIC。
- **KRCORE: A Microsecond-scale RDMA Control Plane for Elastic Computing** — ATC 2022 — 微秒级 RDMA 控制面。
- **PeRF: Preemption-enabled RDMA Framework** — ATC 2024 — 抢占式 RDMA 框架。
- **OSMOSIS: Enabling Multi-Tenancy in Datacenter SmartNICs** — ATC 2024 — SmartNIC 多租户。
- **Tectonic-Shift: A Composite Storage Fabric for Large-Scale ML Training** — ATC 2023 — 大规模 ML 训练存储 Fabric。
- **Designing Transport-Level Encryption for Datacenter Networks** — SIGCOMM 2025 — DCN 传输层加密。

### 3.8 遥测、诊断与可观测性

- ★ **Hawkeye: Diagnosing RDMA Network Performance Anomalies with PFC Provenance** — SIGCOMM 2025 — PFC 溯源诊断 RDMA 异常。
- ★ **SkeletonHunter: Diagnosing and Localizing Network Failures in Containerized Large Model Training** — SIGCOMM 2025 — 容器化大模型训练网络故障定位。
- ★ **Holmes: Localizing Irregularities in LLM Training with Mega-scale GPU Clusters** — NSDI 2025 — 万卡 GPU 集群 LLM 训练异常定位。
- ★ **FLARE: Anomaly Diagnostics for Divergent LLM Training in GPU Clusters of Thousand-Plus Scale** — NSDI 2026 — 千卡以上 LLM 训练异常诊断。
- ★ **Söze: One Network Telemetry Is All You Need for Per-flow Weighted Bandwidth Allocation at Scale** — OSDI 2025 — 网络遥测实现流级加权带宽分配。
- ★ **R-Pingmesh: A Service-Aware RoCE Network Monitoring and Diagnostic System** — SIGCOMM 2024 — 服务感知 RoCE 监控诊断。
- **RD-Probe: Scalable Monitoring With Sufficient Coverage In Complex Datacenter Networks** — SIGCOMM 2024 — 复杂 DCN 可扩展监控。
- **m3: Accurate Flow-Level Performance Estimation using Machine Learning** — SIGCOMM 2024 — ML 流级性能估计。
- **Fathom: Understanding Datacenter Application Network Performance** — SIGCOMM 2023 — 数据中心应用网络性能理解。
- **Hostping: Diagnosing Intra-host Network Bottlenecks in RDMA Servers** — NSDI 2023 — RDMA 服务器主机内瓶颈诊断。
- **Collie: Finding Performance Anomalies in RDMA Subsystems** — NSDI 2022 — RDMA 子系统性能异常发现。
- **Mycroft: Tracing Dependencies in Collective Communication Towards Reliable LLM Training** — SOSP 2025 — 集合通信依赖追踪。
- **Anytest: Localizing the Root Cause of Hardware Transport Performance Anomalies** — SIGCOMM 2026 — 硬件传输性能异常根因定位。
- **FabricPerf: Measuring NIC-less Scale-Up Network through GPU Communication Kernel Profiling** — SIGCOMM 2026 — 无 NIC scale-up 网络测量。
- **The Abstention Protocol: RCA for Clos Fabrics (Operational Systems)** — OSDI 2026 — Clos Fabric 根因分析。
- **Understanding Host Network Stack Latency** — SIGCOMM 2026 — 主机网络栈时延理解。
- **Reasoning about Network Traffic Load Property at Production Scale** — NSDI 2024 — 生产规模流量负载性质推理。
- **Netcastle: Network Infrastructure Testing At Scale** — NSDI 2024 — 大规模网络基础设施测试。
- **Loom: Efficient Capture and Querying of High-Frequency Telemetry** — SOSP 2025 — 高频遥测采集与查询。
- **Heterogeneity at Hyperscale: Characterization and Scheduling of Large Production AI Clusters at Alibaba** — OSDI 2026 — 超大规模 AI 集群刻画。

### 3.9 光交换、可重构网络与拓扑

- **Jupiter Evolving: Transforming Google's Datacenter Network via Optical Circuit Switches and Software-Defined Networking** — SIGCOMM 2022 — Google OCS + SDN 演进。
- ★ **Time-division TCP for Reconfigurable Data Center Networks** — SIGCOMM 2022 — 可重构 DCN 的时间分割 TCP。
- ★ **Lightwave Fabrics: At-Scale Optical Circuit Switching for Datacenter and Machine Learning Systems** — SIGCOMM 2023 — 大规模 OCS 用于 DC 与 ML 系统。
- **TopoOpt: Co-optimizing Network Topology and Parallelization Strategy for Distributed Training Jobs** — NSDI 2023 — 拓扑与并行策略协同优化。
- ★ **NegotiaToR: Towards A Simple Yet Effective On-demand Reconfigurable Datacenter Network** — SIGCOMM 2024 — 按需可重构 DCN。
- ★ **Uniform-Cost Multi-Path Routing for Reconfigurable Data Center Networks** — SIGCOMM 2024 — 可重构 DCN 多路径路由。
- **Shale: A Practical, Scalable Oblivious Reconfigurable Network** — SIGCOMM 2024 — 可扩展 oblivious 可重构网络。
- **Realizing RotorNet: Toward Practical Microsecond Scale Optical Networking** — SIGCOMM 2024 — RotorNet 实用化。
- ★ **Unlocking Superior Performance in Reconfigurable Data Center Networks with Credit-Based Transport** — SIGCOMM 2025 — 可重构 DCN 信用制传输。
- ★ **MixNet: A Runtime Reconfigurable Optical-Electrical Fabric for Distributed Mixture-of-Experts Training** — SIGCOMM 2025 — MoE 光电混合可重构 Fabric。
- ★ **InfiniteHBD: Building Datacenter-Scale High-Bandwidth Domain for LLM with Optical Circuit Switching Transceivers** — SIGCOMM 2025 — OCS 高带宽域。
- ★ **From ATOP to ZCube: Automated Topology Optimization Pipeline and A Highly Cost-Effective Network Topology for Large Model Training** — SIGCOMM 2025 — 拓扑自动优化。
- ★ **Harvest: Adaptive Photonic Switching Schedules for Collective Communication in Scale-up Domains** — SIGCOMM 2026 — scale-up 光子交换调度。
- ★ **Opus: Photonic Rail-Optimized Fabric in ML Datacenters** — SIGCOMM 2026 — ML DC 光子轨道 Fabric。
- **Photonic Rails in ML Datacenters** — HotNets 2025 — ML DC 光轨道。
- **When Light Bends to the Collective Will: A Theory and Vision for Adaptive Photonic Scale-up Domains** — HotNets 2025 — 自适应光子 scale-up 域。
- **Semi-Oblivious Reconfigurable Datacenter Networks** — HotNets 2024 — 半 oblivious 可重构 DCN。
- **A case for server-scale photonic connectivity** — HotNets 2024 — 服务器级光连接。
- **What Is Reconfiguration Delay, Really? An End-to-End View of Photonic Switching** — HotNets 2026 — 光子重配置延迟。
- **Chronos: Prescheduled Circuit Switching for LLM Training** — NAIC 2025（SIGCOMM Workshop） — 预调度电路交换用于 LLM 训练。
- **Reconfigurable Torus Fabrics for Multi-tenant ML** — ASPLOS 2026 — 多租户 ML 可重构 Torus。
- **OpenOptics: Enabling Open Research and Implementation of Optical Data Center Networks** — NSDI 2026 — 开放光 DCN 研究平台。
- **SyncWise: Error-Aware Time Synchronization for Reconfigurable Data Center Networks** — NSDI 2026 — 可重构 DCN 时间同步。

### 3.10 作业调度、流量工程与拥塞感知

- **Multi-Resource Interleaving for Deep Learning Training** — SIGCOMM 2022 — 深度学习训练多资源交错调度。
- ★ **CASSINI: Network-Aware Job Scheduling in Machine Learning Clusters** — NSDI 2024 — 网络感知 ML 集群作业调度，减少拥塞。
- ★ **MAST: Global Scheduling of ML Training across Geo-Distributed Datacenters at Hyperscale** — OSDI 2024 — 跨地理分布式 DC 的 ML 训练全局调度。
- **Shockwave: Fair and Efficient Cluster Scheduling for Dynamic Adaptation in Machine Learning** — NSDI 2023 — ML 集群公平高效调度。
- **Lyra: Elastic Scheduling for Deep Learning Clusters** — EuroSys 2023 — 深度学习集群弹性调度。
- **SiloD: A Co-design of Caching and Scheduling for Deep Learning Clusters** — EuroSys 2023 — 缓存与调度协同设计。
- **JEEVES: The Valet Who Masters the Art of Cross-DC Training Scheduling** — HotNets 2025 — 跨 DC 训练调度。
- ★ **GeoOrchestra: Orchestrating Heterogeneous Geo-Distributed Training with Network-Aware Scheduling** — SIGCOMM 2026 — 网络感知地理分布式训练编排。
- ★ **LEVELLER: Fair Communication Scheduling via Progress-Rate Awareness in Multi-Tenant Training Clusters** — SIGCOMM 2026 — 多租户训练公平通信调度。
- ★ **MonkeyTree: Near-Minimal Congestion for Multi-tenant Training via Migration** — SIGCOMM 2026 — 多租户训练迁移降拥塞。
- ★ **Coflow Scheduling for LLM Training** — SIGCOMM 2025 — LLM 训练 Coflow 调度。
- **Quantifying the Impact of Job Placement and Routing on Network Efficiency in AI Clusters** — NAIC 2025（SIGCOMM Workshop） — 作业放置与路由对 AI 集群网络效率影响。
- **A Fast Solver-Free Algorithm for Traffic Engineering in Large-Scale Data Center Network** — NSDI 2026 — 大规模 DCN 无求解器 TE。
- **Geminet: Learning the Duality-based Topology-Agnostic Update Operator for Lightweight Traffic Engineering in Changing Topologies** — NSDI 2026 — 拓扑变化下轻量 TE。
- **PreTE: Traffic Engineering with Predictive Failures** — SIGCOMM 2025 — 预测故障的 TE。
- **RedTE: Mitigating Subsecond Traffic Bursts with Real-time and Distributed Traffic Engineering** — SIGCOMM 2024 — 亚秒级突发 TE。
- **Hattrick: Solving Multi-Class TE using Neural Models** — SIGCOMM 2025 — 多类 TE。
- **Centralium: A Hybrid Route-Planning Framework for Large-Scale Data Center Network Migrations** — SIGCOMM 2025 — 大规模 DCN 迁移路由规划。
- **Turbo: Efficient Communication Framework for Large-scale Data Processing Cluster** — SIGCOMM 2024 — 大规模数据处理集群通信框架。
- **Suika: Efficient and High-quality Re-scheduling of 3D-parallelized LLM Training Jobs in Shared Clusters** — EuroSys 2026 — 3D 并行 LLM 训练作业重调度。
- **HetAuto: Cross-Cluster Auto-Parallelism for Heterogeneous Distributed Training** — EuroSys 2026 — 异构分布式训练跨集群自动并行。
- **HARP: Orchestrating Automated Parallel Training on Heterogeneous GPU Clusters** — EuroSys 2026 — 异构 GPU 集群自动并行训练。
- **SkyWalker: A Locality-Aware Cross-Region Load Balancer for LLM Inference** — EuroSys 2026 — 跨区域 LLM 推理负载均衡。
- **FlexPipe: Adapting Dynamic LLM Serving Through Inflight Pipeline Refactoring in Fragmented Serverless Clusters** — EuroSys 2026 — 碎片化 Serverless 集群 LLM 服务。
- **Di-PS: System-Algorithm Co-Design for Asynchronous and Heterogeneous Cross-cluster LLM Training at Scale** — NSDI 2026 — 跨集群异步异构训练。
- **Attack of the Bubbles: Straggler-Resilient Pipeline Parallelism for Large Model Training** — NSDI 2026 — 抗 straggler 流水线并行。
- **Robust LLM Training Infrastructure at ByteDance** — SOSP 2025 — ByteDance 训练基础设施可靠性。
- **Sailor: Automating Distributed Training over Dynamic, Heterogeneous, and Geo-distributed Clusters** — SOSP 2025 — 动态异构地理分布式训练。
- **Heterogeneity at Hyperscale: Characterization and Scheduling of Large Production AI Clusters at Alibaba** — OSDI 2026 — 超大规模 AI 集群异构性刻画与调度。
- **Aegis: Contract-Bounded Online Adaptation for Networked Accelerator Clusters** — SIGCOMM 2026 — 网络化加速器集群在线自适应。
- **The Cost of Going Wide: LLM Training across Geo-Distributed GPU Networks** — arXiv 2026（补充） — 地理分布式 LLM 训练成本分析。

---

## 四、非顶会主会/期刊/arXiv 强相关补充

> 这些工作未出现在上述顶会主会录用列表中，但与“AI 集群拥塞与流控”高度相关，建议一并阅读。

### 4.1 研讨会/短文

- ★ **Congestion Control for AI Workloads with Message-Level Signaling** — APNet 2025 — 针对 per-packet LB 导致流级拥塞信号失真，提出消息级拥塞信号。
- ★ **Network Load Balancing with Parallel Flowlets for AI Training Clusters (ParaLet)** — NAIC 2024（SIGCOMM Workshop） — 并行 flowlet 负载均衡。
- ★ **LAPS: Joint Load Balancing and Congestion Control on Unequal-cost Multi-path Data Center Networks** — NAIC 2025（SIGCOMM Workshop） — 非等代价多路径联合 LB 与 CC。
- **Chronos: Prescheduled Circuit Switching for LLM Training** — NAIC 2025（SIGCOMM Workshop） — 预调度电路交换。
- **Quantifying the Impact of Job Placement and Routing on Network Efficiency in AI Clusters** — NAIC 2025（SIGCOMM Workshop） — 作业放置/路由对 AI 集群网络效率影响。
- **TCCL: Co-optimizing Collective Communication and Traffic Routing for GPU-centric Clusters** — NAIC 2024（SIGCOMM Workshop） — GPU 集群集合通信与路由协同。
- **Reconfigurability within Collective Communication Algorithms** — NAIC 2025（SIGCOMM Workshop） — 集合通信算法可重构性。
- **Sparse Collectives: Exploiting Data Sparsity to Improve Communication Efficiency** — NAIC 2025（SIGCOMM Workshop） — 稀疏集合通信。
- **NSX: Large-Scale Network Simulation on an AI Server** — NAIC 2025（SIGCOMM Workshop） — AI 服务器大规模网络仿真。
- **Simulating LLM training workloads for heterogeneous compute and network infrastructure** — NAIC 2025（SIGCOMM Workshop） — 异构算网 LLM 训练仿真。
- **LIFT: Automating Symbolic Execution Optimization with Large Language Models for AI Networks** — NAIC 2025（SIGCOMM Workshop） — AI 网络符号执行优化。

### 4.2 期刊/其他会议

- ★ **PC4: Precision Collective Communication Congestion Control for AI Cluster** — INFOCOM 2025 — 面向 AI 集群的精确集合通信拥塞控制。
- ★ **Congestion Patterns in a Large-scale RDMA Datacenter** — IMC 2025 — 大规模 RDMA 训练集群拥塞实测。
- ★ **Taurus: Towards A High-Performance and Generic Congestion Control Framework for Datacenter Networks** — CoNEXT 2025 — 软硬件协同通用 CC 框架，含主机拥塞。
- ★ **FACC: Rate-adaptive RDMA Congestion Control for AI Clusters** — Journal of Cloud Computing 2025 — 交换机驱动的速率自适应 RDMA CC。
- **Computing-State Driven Proactive Congestion Control for AI Cluster Interconnect Networks** — IEEE TNSM 2026 — 计算状态驱动的主动拥塞控制。
- **P-PFC: Reducing Tail Latency with Predictive PFC in Lossless Data Center Networks** — 期刊/会议论文（补充） — 预测式 PFC 降低尾延迟。
- **End-to-end Congestion Control in Datacenter Networks: A Survey** — Frontiers of Computer Science 2025 — DCN 端到端 CC 综述。
- **A Survey of In-Network Systems for Intelligent, High-Performance AI** — arXiv 2025 — AI 在网系统综述。
- **High-speed Networking for Giga-Scale AI Factories** — arXiv 2026 — 千兆级 AI 工厂高速网络综述。
- **Towards Scale-Up Networking: Challenges and Open Problems** — arXiv 2026 — scale-up 网络挑战与开放问题。
- **ML-for-ML** — arXiv 2026 — ML 系统与网络交叉综述（含 CC、网络感知调度）。
- **Efficient Training of Large Language Models on Distributed Infrastructures: A Survey** — arXiv 2024 — 分布式 LLM 训练系统综述。

### 4.3 arXiv 预印本（强相关，可能后续正式发表）

- ★ **REACT: Tuning Collective Patterns to Alleviate Congestion in Shared AI Clusters** — arXiv 2026 — 在通信库层动态调整集合通信模式缓解共享 AI 集群拥塞。
- ★ **Ethereal: Divide and Conquer Network Load Balancing in Large-Scale Distributed Training** — arXiv 2024 — 单路径流分割 LB，挑战“必须包喷洒”。
- ★ **Hopper: Congestion-Aware Path Selection for Load Balancing in AI Clusters** — arXiv 2025 — 主机侧 RDMA 拥塞感知路径选择。
- ★ **Making Congestion Control Robust to Per-Packet Load Balancing in Datacenters** — arXiv 2025 — 建模并修复逐包 LB 下多类 CCA 的吞吐坍塌。
- **FASTFLOW: Flexible Adaptive Congestion Control for High-Performance Datacenters** — arXiv 2024 — 面向 RoCE 的灵活自适应 CC。
- **Load Balancing for AI Training Workloads** — arXiv 2025 — AI 训练负载均衡分析。
- **Ethereal / C4: Boosting Large-scale Parallel Training Efficiency with C4** — arXiv 2024 — 通信驱动训练优化（C4）。
- **UltraSim: Simulating Large-Scale AI Clusters at Packet Level on GPUs** — arXiv 2026 — GPU 包级 AI 集群仿真。
- **QueueRecall: Host-Side Issuance Frontiers for RoCE-Class GPU Fabrics** — arXiv 2026 — RoCE GPU Fabric 主机侧发送边界/流控。
- **ICCL: An Efficient, Reliable and Observable Collective Communication Library in Large-scale GPU Training Clusters** — arXiv 2025 — 大规模 GPU 训练集合通信库。
- **BandPilot: Toward Performance- and Contention-Aware GPU Dispatching in AI Clusters** — arXiv 2025 — 性能与竞争感知 GPU 调度。
- **TRANSIT: Transparent Scale-in for Multi-Node LLM Training** — arXiv 2026 — 多节点 LLM 训练透明 scale-in。
- **Collective Communication for 100k+ GPUs** — arXiv 2025 — Meta 十万卡集合通信栈。
- **Fire-Flyer AI-HPC: A Cost-Effective Software-Hardware Co-Design for Deep Learning** — arXiv 2024 — 低成本软硬件协同 AI-HPC（含网络设计）。
- **Rail-only: A Low-Latency High-Bandwidth Network for Large-Scale Distributed Training** — arXiv 2023 — 只保留 rail 的训练网络。
- **Insights into DeepSeek-V3: Scaling Challenges and Reflections on Hardware for AI Architectures** — arXiv 2025 — 多平面 Fat-Tree 与 MoE 网络硬件协同。
- **Building Meta's GenAI Infrastructure** — Meta Engineering 2024 — 两个 24k GPU 集群（RoCE 与 InfiniBand）实践。
- **The Llama 3 Herd of Models** — arXiv 2024 — 16k GPU 基础设施、网络与集合通信经验。
- **Alibaba HPN / Meta ROD / Stellar 等生产系统** 的正式论文见上文 3.2。

---

## 五、按会议/年份的检索入口

- SIGCOMM 2022 Program: https://conferences.sigcomm.org/sigcomm/2022/program.html
- SIGCOMM 2023 Accepted: https://conferences.sigcomm.org/sigcomm/2023/list-accepted.html
- SIGCOMM 2024 Accepted: https://conferences.sigcomm.org/sigcomm/2024/accepted-papers/
- SIGCOMM 2025 Accepted: https://conferences.sigcomm.org/sigcomm/2025/accepted-papers/
- SIGCOMM 2026 Accepted: https://conferences.sigcomm.org/sigcomm/2026/accepted/
- NSDI 2022–2026 Technical Sessions: https://www.usenix.org/conference/nsdi26/technical-sessions （将年份替换为 nsdi22…nsdi25）
- OSDI 2022–2026 Technical Sessions: https://www.usenix.org/conference/osdi26/technical-sessions
- ATC 2022–2025 Technical Sessions: https://www.usenix.org/conference/atc25/technical-sessions
- HotNets 2022–2025 Accepted: https://conferences.sigcomm.org/hotnets/2025/accepted.html （替换年份）
- HotNets 2026 Program: https://conferences.sigcomm.org/hotnets/2026/program.html
- SOSP 2023–2026 Accepted: https://sigops.org/s/conferences/sosp/2026/accepted.html （2023 为 https://sosp2023.mpi-sws.org/accepted.html）
- EuroSys 2023–2026 Accepted: https://2026.eurosys.org/papers.html （将年份替换为 2023/2024/2025，路径为 accepted-papers.html）
- ASPLOS 2023–2026: https://asplos-conference.org/asplos2025/ 等
- MLSys 2025–2026 Proceedings: https://proceedings.mlsys.org/paper_files/paper/2026
- NAIC 2024 Workshop Papers: https://conferences.sigcomm.org/sigcomm/2024/workshop-papers/
- NAIC 2025 Workshop Papers: https://conferences.sigcomm.org/sigcomm/2025/workshop/papers-workshop-info/
- APNet 2025 Accepted: https://conferences.sigcomm.org/events/apnet2025/accept.php

---

## 六、按主题快速索引（关键词 → 代表论文）

- **AI 流量特征/立场**：HotNets'22 CC in ML Clusters；HotNets'24 I've Got 99 Problems；HotNets'24 MLTCP；HotNets'26 Cross-Phase Blending。
- **PFC / 无损 / HoL / 死锁**：NSDI'24 ACC；SIGCOMM'25 Revisiting RDMA Reliability for Lossy Fabrics；SIGCOMM'25 Hawkeye；NSDI'25 Pyrrha；SIGCOMM'25 Orderlock；EuroSys'25 Comprehensive Deadlock Prevention；SIGCOMM'26 InfiniFlow；SIGCOMM'26 PSN-PATH；SIGCOMM'26 OBM。
- **信用制/逐跳流控**：NSDI'22 Backpressure Flow Control；EuroSys'23 FlexPass；SIGCOMM'25 Credit-Based Transport；NSDI'25 SIRD；SIGCOMM'26 InfiniFlow。
- **负载均衡/包喷洒**：SIGCOMM'22 PLB；SIGCOMM'23 In-network Reordering RDMA LB；SIGCOMM'25 SGLB；ATC'25 FLB；EuroSys'26 REPS；SIGCOMM'26 Capybara；SIGCOMM'26 PSN-PATH；NAIC'24 ParaLet；NAIC'25 LAPS；arXiv Ethereal/Hopper。
- **集合通信/调度**：NSDI'24 MLT；SIGCOMM'24 Crux/MCCS/MCF；SIGCOMM'25 SyCCL/ResCCL/Coflow；NSDI'25 AutoCCL/OptiReduce；NSDI'26 FAST/ForestColl/HeteCCL；SIGCOMM'26 PReCCL/Theseus/OptCCL/ZipCCL/DynamiQ/Trivance/UBEP/EPIC/LEVELLER/MonkeyTree/HyNA。
- **CC 算法与学习型 CC**：SIGCOMM'23 Host CC；NSDI'25 Mutant/SIRD；ATC'25 Barre/SwCC；EuroSys'24 Astraea；EuroSys'25 Fork/Jury/Marlin；EuroSys'26 Canopy/Learn-to-Probe；NSDI'26 OSCAR/CCC/FRCC/PolicyCache/CCEval；SIGCOMM'26 Odin/CSIG/Queueless and Dropless Rate Control。
- **遥测/诊断**：SIGCOMM'24 R-Pingmesh/RD-Probe/m3；SIGCOMM'25 Hawkeye/SkeletonHunter；NSDI'25 Holmes；NSDI'26 FLARE；OSDI'25 Söze；SOSP'25 Mycroft；SIGCOMM'26 Anytest/FabricPerf。
- **生产 Fabric/部署**：SIGCOMM'24 HPN/Meta RoCE；SIGCOMM'25 Stellar/Astral/Falcon/MixNet/InfiniteHBD/ATOP→ZCube；SIGCOMM'26 Connecting 100K+ GPUs/Pegasus/Opus；NSDI'24 MegaScale；EuroSys'26 MegaScale-MoE；NSDI'26 Matryoshka。
- **光交换/可重构**：SIGCOMM'22 Jupiter Evolving/Time-division TCP；SIGCOMM'23 Lightwave Fabrics；SIGCOMM'24 NegotiaToR/Uniform-Cost Multipath/Shale/RotorNet；SIGCOMM'25 Credit-Based Transport/MixNet/InfiniteHBD/ATOP→ZCube；SIGCOMM'26 Harvest/Opus；HotNets'25 Photonic Rails；HotNets'26 Cross-Phase/What Is Reconfiguration Delay。

---

> 备注：本清单由各会议官方录用列表、论文页面与检索结果整理；2026 年会议按当前已公开录用列表收录。若需要，可进一步导出为 BibTeX 或按“论文—作者—PDF 链接”的 CSV 表格。
