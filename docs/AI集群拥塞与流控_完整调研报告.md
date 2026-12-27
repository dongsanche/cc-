# AI 集群网络拥塞控制与流控：顶会论文调研（2022–2026）

> 调研日期：2026-12-26  
> 覆盖会议：SIGCOMM、NSDI、HotNets、SOSP、OSDI、EuroSys、ASPLOS、ATC、MLSys  
> 覆盖年份：2022–2026（2026 年按已公布录用列表收录）  
> 关注主题：AI/ML/LLM 训练与推理集群中的拥塞控制（CC）、流控（PFC/credit/接收端驱动/逐跳反压）、负载均衡与多路径、RDMA/传输层、集合通信与通信调度、在网计算/SmartNIC、遥测与诊断、AI Fabric 架构、光交换/可重构拓扑、拥塞感知调度。  
> 说明：本文件为**单文件完整版**，已合并原调研清单与分类标注版，并对重复条目去重；全文共收录 319 篇论文（含顶会主会、workshop、期刊/其他会议与 arXiv 补充），每篇均给出硬件支持、开源代码、协议改动三项工程属性。  
>
> **文档结构**：一、调研说明与标注口径；二、研究脉络速览；三、必读推荐 Top 25；四、分类论文清单（4.1–4.13，含逐篇硬件/开源/协议标注）；五、开源代码核实结果；六、统计与工程选型建议；七、检索入口与主题索引。

---

## 一、调研说明与标注口径

| 维度 | 取值 | 含义 |
|------|------|------|
| **硬件支持** | `否` | 纯软件即可：普通商用服务器/GPU + 标准以太网或 InfiniBand，或纯仿真/分析 |
| | `可选` | 软件实现为主，但需要或受益于现有商用硬件特性（RDMA NIC、可编程交换机 P4/INT、SmartNIC、GPU 互连等）；通常不用新造硬件 |
| | `是` | 强依赖特定硬件：新交换机流水线/队列、可编程或定制 RNIC、SmartNIC/DPU、FPGA/ASIC、OCS/光交换、专用 scale-up 互连、生产级定制 Fabric 等 |
| **开源代码** | `有（链接）` | 找到公开仓库（首选作者官方 artifact / 组织仓库） |
| | `未见` | 检索后未发现公开代码（多见于生产部署、立场/愿景、测量类论文） |
| | `未核实` | 尚未逐一确认，尤其是 2026 最新论文与部分 workshop 论文 |
| **修改协议** | `否` | 不改网络协议：仅应用层、集合通信库、调度器、仿真器、分析/测量工具 |
| | `部分` | 基于现有协议/字段做有限扩展或配置（ECN/INT/PFC、ECMP、重排序、header 复用等），不改线协议语义 |
| | `是` | 需要修改传输协议、CC 行为、NIC/交换机数据面、路由/流控机制或新增头部/信号 |

> 说明：
> - 同一论文只保留一次，归入最贴近的主类；原清单中的重复项已合并。
> - “硬件支持”针对**论文方案本身**而言：例如生产集群论文的方案通常依赖其定制 Fabric，因此标 `是`，即使读者只借鉴设计思想而不采购硬件。
> - “开源代码”核实主要基于 GitHub 仓库检索（仓库名/描述/README 匹配论文名称），可能存在未收录的 artifact；标注 `未见/未核实` 不代表一定没有代码。
> - 开源核实结果汇总见文末 **第五部分**。

---

## 二、研究脉络速览

1. **AI 流量不是传统 DCN 流量的放大版**：同步集合通信（AllReduce/AllToAll）、长流、象流、周期性强、多路径并发、Incast、阶段化（phase）明显。HotNets'22 的《Congestion Control in Machine Learning Clusters》直接指出“公平共享”在 ML 集群未必是理想目标；HotNets'24 的 MLTCP 进一步讨论用 CC 近似集中式流调度；HotNets'26 的 Cross-Phase Blending 则提出按 phase 维护传输状态。
2. **逐包负载均衡（packet spraying）与流级 CC 存在根本冲突**：APNet'25 的 Message-Level Signaling 指出，per-packet LB 会把同一流分散到多条路径，传统基于流的拥塞信号失真；SIGCOMM'26 出现 Odin（All-to-All 下的 CC）、PSN-PATH（多路径 RDMA 遇上有损网络）、CSIG（拥塞信号）等新工作。
3. **无损网络/PFC 的代价被系统性地重新审视**：NSDI'24 的 ACC 重新设计无损以太网 CC；SIGCOMM'25 的 Revisiting RDMA Reliability for Lossy Fabrics 直接挑战“必须无损”的假设；Hawkeye 用 PFC provenance 做异常诊断；Pyrrha、InfiniFlow、Credit-Based Transport 等从流控/信用/虚拟通道角度解决 HoL 阻塞与死锁。
4. **领域专用传输层成为主线**：MLT（NSDI'24）、SIRD（NSDI'25）、Barre（ATC'25）、SwCC（ATC'25）、SGLB（SIGCOMM'25）、Odin/CSIG（SIGCOMM'26）等面向 AI 集群设计传输与 CC，而非直接套用 DCQCN/TIMELY/HPCC。
5. **集合通信与网络协同调度**：Crux、MCCS、Multi-Commodity Flow、SyCCL、ResCCL、Coflow Scheduling、AutoCCL、OptiReduce、FAST、ForestColl、HeteCCL、PReCCL、Theseus、OptCCL 等把集合通信算法、拓扑、路由、任务调度与拥塞规避联合优化。
6. **生产级 Fabric 与可观测性**：Alibaba HPN / Stellar、Meta RoCE、Astral、Falcon、Pegasus、Opus、Connecting 100K+ GPUs 等给出超大规模部署经验；Hawkeye、Holmes、FLARE、Söze、Mycroft、R-Pingmesh、FabricPerf 等强调拥塞/故障根因定位。
7. **光交换/可重构与 scale-up**：Lightwave Fabrics、MixNet、InfiniteHBD、ATOP→ZCube、Harvest、Opus、Photonic Rails、Reconfigurable Torus Fabrics 等通过拓扑重构缓解拥塞；HotNets'26 出现 scale-up 网络专题。

---

## 三、必读推荐（Top 25，按主题挑读）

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

> 各论文的硬件支持、开源代码、协议改动标注见第四部分分类表。

---

## 四、分类论文清单

### 4.1 立场、愿景、流量特征与测量

- 本类以立场/愿景和测量分析为主，**多数不需要新硬件、也不需要改协议**；涉及具体机制（packet trimming、组播、光互连）的少数论文需要硬件或协议改动。

| 论文（会议/年份） | 硬件 | 开源 | 改协议 | 说明 |
|---|---|---|---|---|
| **Congestion Control in Machine Learning Clusters** (HotNets 2022) | 否 | 未见 | 否 | ML 集群 CC 立场论文；提出自适应不公平、集合通信感知等方向 |
| **Understanding Host Interconnect Congestion** (HotNets 2022) | 可选 | 未核实 | 否 | 主机内互连（PCIe/NVLink 等）拥塞测量与分析 |
| **Load Balancers Need In-Band Feedback Control** (HotNets 2022) | 否 | 未见 | 是 | 立场：LB 需要带内反馈控制，需协议/交换机支持反馈信号 |
| **Datacenter Network Deserves Better Traffic Models** (HotNets 2023) | 否 | 未见 | 否 | 反思数据中心（含 ML）流量模型 |
| **Harnessing ML For Network Protocol Assessment: A Congestion Control Use Case** (HotNets 2023) | 否 | 未核实 | 否 | 用 ML 评估 CC 协议 |
| **I've Got 99 Problems But FLOPS Ain't One** (HotNets 2024) | 否 | 未见 | 否 | 超大规模 AI 训练集群的网络挑战与方向 |
| **Approximating Centralized Flow Scheduling with Congestion Control for DNN Training (MLTCP)** (HotNets 2024) | 否 | 未核实 | 是 | 用端主机 CC 近似集中式流调度 |
| **When ML Training Cuts Through Congestion: Just-in-Time Gradient Compression via Packet Trimming** (HotNets 2024) | 是 | 未见 | 是 | 拥塞时用交换机 packet trimming 做即时梯度压缩 |
| **Application-Defined Coflow Processors** (HotNets 2024) | 是 | 未见 | 是 | 应用定义 Coflow 处理器（可编程网络/网卡卸载） |
| **FlowPulse: Catching Network Failures in ML Clusters** (HotNets 2025) | 可选 | 未核实 | 否 | 利用流探测/现有遥测捕捉 ML 集群网络故障 |
| **Mitigating Inter-datacenter Incast with a Proxy** (HotNets 2025) | 否 | 未见 | 否 | 应用层代理缓解跨 DC Incast |
| **One to Many: Closing the Bandwidth Gap in AI Datacenters with Scalable Multicast** (HotNets 2025) | 是 | 未见 | 是 | AI DC 可扩展组播（需交换机组播能力/协议支持） |
| **Photonic Rails in ML Datacenters** (HotNets 2025) | 是 | 未见 | 是 | ML 数据中心光轨道互连架构 |
| **JEEVES: The Valet Who Masters the Art of Cross-DC Training Scheduling** (HotNets 2025) | 否 | 未见 | 否 | 跨 DC 训练调度（软件调度器） |
| **Lost in Translation: The Search for Meaning in Network-Attached AI Accelerator Disaggregation** (HotNets 2025) | 是 | 未见 | 是 | 网络附着 AI 加速器解耦架构愿景 |
| **Your network doesn't end at the NIC** (HotNets 2025) | 可选 | 未见 | 否 | 主机内网络视角（NIC 之后仍有多层互连） |
| **When Light Bends to the Collective Will: A Theory and Vision for Adaptive Photonic Scale-up Domains** (HotNets 2025) | 是 | 未见 | 部分 | 自适应光子 scale-up 域的理论与愿景 |
| **Cross-Phase Blending: Why AI Fabrics Need Phase-Aware Transport** (HotNets 2026) | 可选 | 未核实 | 是 | AI Fabric 按训练 phase 维护传输状态（PICCA） |
| **Collectives Are Network Programs** (HotNets 2026) | 可选 | 未见 | 是 | 将集合通信视为网络程序，需要网络可编程接口 |
| **Breaking Temporal Symmetry in Collective Communication Algorithms** (HotNets 2026) | 否 | 未核实 | 否 | 打破集合通信算法的时间对称性（算法/调度） |
| **Scale-up networking: the next frontier for networking research** (HotNets 2026) | 是 | 未见 | 否 | scale-up 网络研究前沿（愿景） |
| **Understanding Contention in GPU Scale-Up Domains** (HotNets 2026) | 是 | 未核实 | 否 | GPU scale-up 域（NVLink/CXL 等）竞争测量 |
| **Programmable Scale-Up Switches for Software-Defined GPU Fabrics** (HotNets 2026) | 是 | 未见 | 是 | 可编程 scale-up 交换机 |
| **What Is Reconfiguration Delay, Really? An End-to-End View of Photonic Switching** (HotNets 2026) | 是 | 未核实 | 否 | 光子交换重配置延迟的端到端测量 |
| **The NIC Needs An Operating System** (HotNets 2026) | 是 | 未见 | 部分 | NIC 可编程化/OS 化愿景 |
| **(Cache) Congestion Control** (HotNets 2026) | 否 | 未见 | 否 | 缓存拥塞控制（非网络拥塞，主题间接相关） |
| **Principles for Internet Congestion Management** (SIGCOMM 2024) | 否 | 未见 | 是 | 互联网拥塞管理原则（CC 行为/生态） |
| **Towards provably performant congestion control** (NSDI 2024) | 否 | 未见 | 是 | 可证明性能的 CC 设计（理论） |
| **Congestion Patterns in a Large-scale RDMA Datacenter** (IMC 2025) | 可选 | 未见 | 否 | 大规模 AI RDMA 训练集群拥塞实测（强烈推荐） |

---

### 4.2 生产系统、AI Fabric 与网络架构

- 生产集群/Fabric 类论文大多**强依赖定制硬件与拓扑**（`是`），开源代码很少（生产系统）；协议层面常见 `是/部分`，因为要配合新拓扑、路由、CC 或通信栈。

| 论文（会议/年份） | 硬件 | 开源 | 改协议 | 说明 |
|---|---|---|---|---|
| **Alibaba HPN: A Data Center Network for Large Language Model Training** (SIGCOMM 2024) | 是 | 未见 | 是 | 阿里 LLM 训练专用双平面两层网络（单轨/双轨） |
| **RDMA over Ethernet for Distributed Training at Meta Scale** (SIGCOMM 2024) | 是 | 未见 | 部分 | Meta 万卡 RoCE 生产集群：拓扑、路由、CC、运维 |
| **Alibaba Stellar: A New Generation RDMA Network for Cloud AI** (SIGCOMM 2025) | 是 | 未见 | 是 | 阿里云新一代 AI RDMA 网络 |
| **Astral: A Datacenter Infrastructure for Large Language Model Training at Scale** (SIGCOMM 2025) | 是 | 未见 | 部分 | 腾讯大规模 LLM 训练基础设施 |
| **Falcon: A Reliable, Low Latency Hardware Transport** (SIGCOMM 2025) | 是 | 未见 | 是 | Google 硬件可靠低延迟传输，支持多 ULP 与 PFC |
| **MixNet: A Runtime Reconfigurable Optical-Electrical Fabric for Distributed Mixture-of-Experts Training** (SIGCOMM 2025) | 是 | 未见 | 是 | MoE 训练光电混合可重构 Fabric |
| **InfiniteHBD: Building Datacenter-Scale High-Bandwidth Domain for LLM with Optical Circuit Switching Transceivers** (SIGCOMM 2025) | 是 | 未见 | 是 | 基于 OCS 收发器的 LLM 高带宽域 |
| **From ATOP to ZCube: Automated Topology Optimization Pipeline and A Highly Cost-Effective Network Topology for Large Model Training** (SIGCOMM 2025) | 是 | 未见 | 部分 | 大模型训练拓扑自动优化（需按新拓扑布线） |
| **Connecting 100K+ GPUs: Building the Communication Stack for Large-Scale LLM Training** (SIGCOMM 2026) | 是 | 未见 | 是 | Meta 十万卡级 LLM 通信栈 |
| **Pegasus: A Data Center Network for Bare-Metal AI Cloud** (SIGCOMM 2026) | 是 | 未见 | 部分 | 裸金属 AI 云数据中心网络 |
| **Opus: Photonic Rail-Optimized Fabric in ML Datacenters** (SIGCOMM 2026) | 是 | 未见 | 是 | ML 数据中心光子轨道优化 Fabric |
| **HyNA: Taming Tail Latency in MoE Training with Hybrid Switch Silicon** (SIGCOMM 2026) | 是 | 未见 | 是 | 混合交换芯片缓解 MoE 训练尾延迟 |
| **Aegis: Contract-Bounded Online Adaptation for Networked Accelerator Clusters** (SIGCOMM 2026) | 可选 | 未见 | 部分 | 网络化加速器集群契约式在线自适应（控制器软件 + 遥测） |
| **FabricPerf: Measuring NIC-less Scale-Up Network through GPU Communication Kernel Profiling** (SIGCOMM 2026) | 可选 | 未核实 | 否 | 通过 GPU 通信 kernel profiling 测量无 NIC scale-up 网络 |
| **MegaScale: Scaling Large Language Model Training to More Than 10,000 GPUs** (NSDI 2024) | 是 | 未见 | 部分 | ByteDance 万卡训练系统与网络诊断 |
| **MegaScale-MoE: Large-Scale Communication-Efficient Training of Mixture-of-Experts Models in Production** (EuroSys 2026) | 是 | 未见 | 部分 | 生产级 MoE 训练通信优化 |
| **MegaScale-Infer: Efficient Mixture-of-Experts Model Serving with Disaggregated Expert Parallelism** (SIGCOMM 2025) | 是 | 未核实 | 部分 | MoE 推理解耦专家并行 |
| **ByteScale: Communication-Efficient Scaling of LLM Training with a 2048K Context Length on 16384 GPUs** (SIGCOMM 2025) | 是 | 未见 | 部分 | 长上下文大模型训练通信扩展 |
| **Matryoshka: Realizing Hyperscale Data Center Network Design for the AI Era** (NSDI 2026) | 是 | 未见 | 部分 | AI 时代超大规模 DCN 设计 |
| **Starfish: A Topology-Routing Co-Design for Small-Scale Data Centers** (NSDI 2026) | 是 | 未见 | 部分 | 小规模 DC 拓扑-路由协同设计 |
| **Bifrost: Alibaba's Next-Generation VPC Network with High-Performance Multipath Reliable Transport** (NSDI 2026) | 是 | 未见 | 是 | 阿里下一代 VPC 多路径可靠传输 |
| **Robust LLM Training Infrastructure at ByteDance** (SOSP 2025) | 可选 | 未见 | 否 | ByteDance 大模型训练基础设施可靠性工程 |
| **Sailor: Automating Distributed Training over Dynamic, Heterogeneous, and Geo-distributed Clusters** (SOSP 2025) | 可选 | 未核实 | 否 | 动态/异构/地理分布式训练自动化编排 |
| **Heterogeneity at Hyperscale: Characterization and Scheduling of Large Production AI Clusters at Alibaba** (OSDI 2026) | 可选 | 未见 | 否 | 阿里超大规模 AI 集群异构性刻画与调度 |
| **ByteDance Jakiro: Enabling RDMA and TCP over Virtual Private Cloud** (SIGCOMM 2025) | 是 | 未见 | 是 | VPC 上融合 RDMA 与 TCP |
| **Vela: A Virtualized LLM Training System with GPU Direct RoCE** (ASPLOS 2025) | 是 | 未核实 | 部分 | GPU Direct RoCE 虚拟化 LLM 训练系统 |
| **MSCCL++: Rethinking GPU Communication Abstractions for AI Inference** (ASPLOS 2026) | 可选 | 有（github.com/microsoft/mscclpp） | 否 | AI 推理 GPU 通信抽象与库 |
| **Reconfigurable Torus Fabrics for Multi-tenant ML** (ASPLOS 2026) | 是 | 未见 | 是 | 多租户 ML 可重构 Torus Fabric |
| **fabric-lib: RDMA Point-to-Point Communication for LLM Systems** (MLSys 2026) | 可选 | 未核实 | 否 | LLM 系统 RDMA 点对点通信库 |
| **UCCL-Tran: An Extensible Software Transport Layer for GPU Networking** (OSDI 2026) | 可选 | 有（github.com/uccl-project/uccl） | 是 | 可扩展 GPU 网络软件传输层 |
| **UEP: Portable Expert-Parallel Communication** (OSDI 2026) | 可选 | 未核实 | 否 | 可移植专家并行通信库 |
| **RoCE BALBOA: Service-Enhanced RDMA Offload Engine for Data Center SmartNICs** (OSDI 2026) | 是 | 有（github.com/fpgasystems/BALBOA_AE） | 是 | SmartNIC 上的 RoCE 卸载引擎 |
| **FuseLink: Enabling Efficient GPU Communication over Multiple NICs** (OSDI 2025) | 可选 | 有（github.com/axio-project/FuseLink） | 部分 | 多 NIC 聚合 GPU 通信 |
| **Handling Network Faults in Distributed AI Training: Failover is Now an Option** (EuroSys 2026) | 可选 | 未见 | 否 | 分布式 AI 训练网络故障切换（系统层容错） |
| **Multipath Collective Communication Beyond Scale-up Networks in GPU Clouds** (EuroSys 2026) | 可选 | 未核实 | 部分 | 超出 scale-up 网络的多路径集合通信 |
| **DistTrain: Addressing Model and Data Heterogeneity with Disaggregated Training for Multimodal LLMs** (SIGCOMM 2025) | 可选 | 未核实 | 否 | 多模态 LLM 解耦训练系统 |
| **Software-based Live Migration for RDMA** (SIGCOMM 2025) | 是 | 未见 | 部分 | RDMA 软件热迁移（依赖 RNIC 连接状态迁移） |
| **Device-Assisted Live Migration of RDMA Devices** (SOSP 2025) | 是 | 未见 | 是 | 设备辅助 RDMA 热迁移（RNIC/驱动接口） |
| **Practical and Scalable RDMA Connection Sharing for HPC Workload** (EuroSys 2026) | 可选 | 未见 | 部分 | RDMA 连接共享（驱动/中间件层） |
| **LCMP: Distributed Long-Haul Cost-Aware Multi-Path Routing for Inter-Datacenter RDMA Networks** (EuroSys 2026) | 可选 | 未见 | 部分 | 跨 DC RDMA 成本感知多路径路由 |
| **Di-PS: System-Algorithm Co-Design for Asynchronous and Heterogeneous Cross-cluster LLM Training at Scale** (NSDI 2026) | 可选 | 未核实 | 否 | 跨集群异步异构 LLM 训练系统算法协同 |
| **Attack of the Bubbles: Straggler-Resilient Pipeline Parallelism for Large Model Training** (NSDI 2026) | 否 | 未核实 | 否 | 抗 straggler 的流水线并行调度 |
| **SkeletonHunter: Diagnosing and Localizing Network Failures in Containerized Large Model Training** (SIGCOMM 2025) | 可选 | 未见 | 否 | 容器化大模型训练网络故障定位（遥测/诊断） |
| **GeDES: GPU-Driven Discrete Event Network Simulator** (EuroSys 2026) | 可选 | 未核实 | 否 | GPU 加速离散事件网络仿真器 |
| **Supercharging Packet-level Network Simulation of Large Model Training via Memoization and Fast-Forwarding** (NSDI 2026) | 否 | 未核实 | 否 | 大模型训练包级仿真加速 |
| **Enabling AI Network Cross-Layer Design and Operations with Arcadia: A Simulation Platform at Scale** (NSDI 2026) | 否 | 未核实 | 否 | AI 网络跨层设计与仿真平台 |
| **DistDPU: A Disaggregated DPU Architecture for High-Performance and Cost-Efficient AI Clouds** (SIGCOMM 2026) | 是 | 未见 | 是 | 面向 AI 云的解耦 DPU 架构 |
| **TurboBus: Pooling PCIe Bandwidth for LLM Workloads via Scale-Up Fabrics** (SIGCOMM 2026) | 是 | 未见 | 是 | scale-up Fabric 汇聚 PCIe 带宽 |
| **Efficient and Flexible Datapaths for Fine-Grained Rack-Scale Interconnects with Elastic QP** (SIGCOMM 2026) | 是 | 未见 | 是 | 机架级互连 Elastic QP（新 QP/datapath 语义） |
| **Design and Operation of Shared Machine Learning Clusters on Campus** (ASPLOS 2025) | 可选 | 未核实 | 否 | 校园共享 ML 集群设计与运维经验 |
| **Understanding Stragglers in Large Model Training Using What-if Analysis** (OSDI 2025) | 可选 | 未核实 | 否 | 大模型训练长尾根因 what-if 分析 |
| **TrainMover: An Interruption-Resilient Runtime for ML Training** (OSDI 2026) | 可选 | 未核实 | 否 | ML 训练中断弹性运行时 |
| **StreamEP: Straggler-Tolerant MoE Decoding without Communication Barriers** (SOSP 2026) | 可选 | 未核实 | 否 | 容忍 straggler 的 MoE 解码 |
| **TensorHub: Scalable and Elastic Weight Transfer for LLM RL Training** (SOSP 2026) | 可选 | 未核实 | 否 | LLM RL 训练权重的弹性传输 |
| **A Few GPUs, A Whole Lotta Scale: Faithful LLM Training Emulation with CrystalLLM** (SOSP 2026) | 否 | 未核实 | 否 | LLM 训练高保真模拟/仿真 |

---

### 4.3 拥塞控制算法（CC）

- 本类是“改协议”比例最高的类别：绝大多数论文本质上就是**新的传输层 CC 行为**（`是`）。
- 硬件上分两类：纯端主机/仿真/学习的 CC（`否` 或 `可选`），以及依赖可编程交换机 INT、可编程 RNIC/SmartNIC、lossless Ethernet 的 CC（`是`）。

| 论文（会议/年份） | 硬件 | 开源 | 改协议 | 说明 |
|---|---|---|---|---|
| **PowerTCP: Pushing the Performance Limits of Datacenter Networks** (NSDI 2022) | 可选 | 未核实 | 是 | 接收端驱动窗口/信用式 DCN 传输 |
| **Bolt: Sub-RTT Congestion Control for Ultra-Low Latency** (NSDI 2023) | 是 | 未见 | 是 | 基于带内遥测的亚 RTT 拥塞控制（需交换机支持） |
| **Poseidon: ... INT-based CC** (NSDI 2023) | 是 | 未核实 | 是 | 利用 INT 解决 CC 盲区（需可编程交换机） |
| **Host Congestion Control** (SIGCOMM 2023) | 可选 | 未核实 | 是 | 主机侧拥塞控制，减少网络内排队 |
| **Revisiting Congestion Control for Lossless Ethernet (ACC)** (NSDI 2024) | 是 | 有（github.com/WonderCharlie/ACC） | 是 | ACK 驱动无损以太网 CC；SoftRoCE 实现，实验需 Tofino TCD 标记 |
| **Harmony: A Congestion-free Datacenter Architecture** (NSDI 2024) | 是 | 未核实 | 是 | 无拥塞数据中心架构（交换机/网卡配合的有界排队） |
| **PPT: A Pragmatic Transport for Datacenters** (SIGCOMM 2024) | 可选 | 未核实 | 是 | 实用数据中心传输协议 |
| **Keeping an Eye on Congestion Control in the Wild with Nebby** (SIGCOMM 2024) | 可选 | 未核实 | 否 | 现网 CC 监测与行为识别（被动测量） |
| **CCAnalyzer: An Efficient and Nearly-Passive Congestion Control Classifier** (SIGCOMM 2024) | 可选 | 未核实 | 否 | 近乎被动的 CC 分类器 |
| **Astraea: Towards Fair and Efficient Learning-based Congestion Control** (EuroSys 2024) | 否 | 未核实 | 是 | 学习型 CC 的公平与效率 |
| **Mutant: Learning Congestion Control from Existing Protocols via Online Reinforcement Learning** (NSDI 2025) | 否 | 未核实 | 是 | 基于在线 RL 从既有协议学习 CC |
| **SIRD: A Sender-Informed, Receiver-Driven Datacenter Transport Protocol** (NSDI 2025) | 可选 | 未核实 | 是 | 接收端驱动 + 发送端告知的 DCN 传输协议 |
| **Pyrrha: Congestion-Root-Based Flow Control to Eliminate Head-of-Line Blocking in Datacenter** (NSDI 2025) | 可选 | 未核实 | 是 | 基于拥塞根的流控，消除 HoL 阻塞 |
| **White-Boxing RDMA with Packet-Granular Software Control** (NSDI 2025) | 是 | 未核实 | 是 | 包粒度软件可控 RDMA（需可编程 RNIC/内核旁路改造） |
| **Fork: A Dual Congestion Control Loop for Small and Large Flows in Datacenters** (EuroSys 2025) | 否 | 未核实 | 是 | 大小流双 CC 控制环 |
| **Enabling Virtual Priority in Data Center Congestion Control** (EuroSys 2025) | 是 | 未见 | 是 | DCN CC 中引入虚拟优先级（需 NIC/交换机队列支持） |
| **Introspective Congestion Control for Consistent High Performance** (EuroSys 2025) | 否 | 未核实 | 是 | 内省式 CC，保持稳定高性能 |
| **Achieving Fairness Generalizability for Learning-based Congestion Control with Jury** (EuroSys 2025) | 否 | 未核实 | 是 | 学习型 CC 的公平泛化（Jury） |
| **Marlin: Enabling High-Throughput Congestion Control Testing in Large-Scale Networks** (EuroSys 2025) | 可选 | 未核实 | 否 | 大规模 CC 测试框架（测试工具，不改协议） |
| **Barre: Empowering Simplified and Versatile Programmable Congestion Control in High-Speed AI Clusters** (ATC 2025) | 是 | 未见 | 是 | 400G AI/HPC 集群可编程 CC（BlueField-3 SmartNIC） |
| **SwCC: Software-Programmable and Per-Packet Congestion Control in RDMA Engine** (ATC 2025) | 是 | 未核实 | 是 | RDMA 引擎内软件可编程逐包 CC |
| **CClinguist: An Expert-Free Framework for Future-Compatible Congestion Control Algorithm Identification** (SIGCOMM 2025) | 可选 | 未核实 | 否 | CC 算法自动识别（被动测量） |
| **OSCAR: O(1)-Step Convergence and Readily-deployable Congestion Control** (NSDI 2026) | 可选 | 未核实 | 是 | O(1) 步收敛、易部署的 DCN CC（Outstanding Paper） |
| **CCC: Re-architecting Delay-based Congestion Control in Datacenter Networks** (NSDI 2026) | 可选 | 未核实 | 是 | 重构时延型 DCN CC（解决拥塞信息推断 CiD 问题） |
| **FRCC: Towards Provably Fair and Robust Congestion Control** (NSDI 2026) | 否 | 未核实 | 是 | 可证明公平且鲁棒的 CC |
| **PolicyCache: Intra-flow Learning in Congestion Control** (NSDI 2026) | 否 | 未核实 | 是 | 流内学习 CC 策略缓存 |
| **CCEval: Accurately and Confidently Evaluating Performance Metrics of Congestion Control Algorithms for Datacenter Networks** (NSDI 2026) | 可选 | 未核实 | 否 | DCN CC 指标评估方法 |
| **Mortise: Auto-tuning Congestion Control to Optimize QoE via Network-Aware Parameter Optimization** (NSDI 2026) | 否 | 未核实 | 部分 | CC 参数自动调优（面向 QoE） |
| **Managing Congestion Control Heterogeneity on the Internet with Approximate Performance Isolation** (NSDI 2026) | 否 | 未核实 | 是 | 异构 CC 共存与近似性能隔离 |
| **BURST: Seeking High-performance, Interoperability and Scalability in Soft-RDMA** (NSDI 2026) | 可选 | 未核实 | 是 | 软件 RDMA 的高性能、互操作与可扩展传输 |
| **Canopy: Property-Driven Learning for Congestion Control** (EuroSys 2026) | 否 | 未核实 | 是 | 属性驱动的学习型 CC |
| **Learn-to-Probe: Achieving Signal Distinguishability in Learning-based Congestion Control** (EuroSys 2026) | 否 | 未核实 | 是 | 学习型 CC 的可区分探测信号 |
| **Odin: Rethinking Congestion Control under All-to-All Traffic** (SIGCOMM 2026) | 可选 | 未核实 | 是 | All-to-All 流量下的 CC 重新设计 |
| **CSIG: Congestion Signaling for Datacenter Transports** (SIGCOMM 2026) | 可选 | 未核实 | 是 | 面向 DCN 传输的拥塞信号设计 |
| **Queueless and Dropless Rate Control** (SIGCOMM 2026) | 可选 | 未核实 | 是 | 无队列、无丢包的速率控制 |
| **Improving Evaluation of Heterogenous Congestion Control Algorithm Interactions** (SIGCOMM 2026) | 否 | 未核实 | 否 | 异构 CC 交互评估方法 |
| **Credit-Guided Congestion Control on Wafer-Scale On-Chip Networks for Molecular Dynamics** (SIGCOMM 2026) | 是 | 未见 | 是 | 晶圆级片上网络信用引导 CC |
| **Forewarned is Forearmed: A Responsive Congestion Control with Non-intrusive Uplink Dynamics Capture** (SIGCOMM 2026) | 否 | 未核实 | 是 | 捕捉上行链路动态的响应式 CC |
| **Starvation in End-to-End Congestion Control** (SIGCOMM 2022) | 否 | 未见 | 部分 | 端到端 CC 的饥饿问题分析 |
| **Elasticity Detection: A Building Block for Internet Congestion Control** (SIGCOMM 2022) | 否 | 未核实 | 是 | 链路弹性检测作为 CC 构建块 |
| **PLB: Congestion Signals are Simple and Effective for Network Load Balancing** (SIGCOMM 2022) | 可选 | 未核实 | 是 | 用拥塞信号做数据中心负载均衡 |
| **dcPIM: Near-Optimal Proactive Datacenter Transport** (SIGCOMM 2022) | 可选 | 未核实 | 是 | 主动式近最优数据中心传输 |
| **Backpressure Flow Control** (NSDI 2022) | 是 | 未核实 | 是 | 逐跳反压流控（需可编程交换机支持） |
| **RDC: Energy-Efficient Data Center Network Congestion Relief with Topological Reconfigurability at the Edge** (NSDI 2022) | 是 | 未见 | 部分 | 边缘拓扑可重构缓解拥塞（光交换/可重构硬件） |
| **Pudica: Toward Near-Zero Queuing Delay in Congestion Control for Cloud Gaming** (NSDI 2024) | 否 | 未核实 | 是 | 近零排队时延 CC（云游戏，方法可迁移） |

---

### 4.4 流控、PFC、无损网络、缓冲与可靠性

- 本类**几乎都依赖交换机/NIC 硬件行为**（PFC、共享缓冲、虚拟通道、信用、重排等），因此硬件 `是/可选` 占绝大多数；协议 `是` 也占绝大多数。
- 诊断类（Hawkeye）与死锁分析类（Orderlock）协议改动较小。

| 论文（会议/年份） | 硬件 | 开源 | 改协议 | 说明 |
|---|---|---|---|---|
| **Reverie: Low Pass Filter-Based Switch Buffer Sharing for Datacenters with RDMA and TCP Traffic** (NSDI 2024) | 是 | 未核实 | 部分 | RDMA/TCP 混合流量的交换机缓冲共享 |
| **Credence: Augmenting Datacenter Switch Buffer Sharing with ML Predictions** (NSDI 2024) | 是 | 未见 | 部分 | ML 预测辅助交换机缓冲共享 |
| **Harmonic: Hardware-assisted RDMA Performance Isolation for Public Clouds** (NSDI 2024) | 是 | 未见 | 是 | 硬件辅助 RDMA 性能隔离 |
| **Masking Corruption Packet Losses in Datacenter Networks with Link-local Retransmission** (SIGCOMM 2023) | 是 | 未见 | 是 | 链路本地重传掩盖损坏丢包 |
| **Augmented Queue: A Scalable In-Network Abstraction for Data Center Network Sharing** (SIGCOMM 2023) | 是 | 未核实 | 是 | 增强队列实现 DCN 共享 |
| **Fast, Scalable, and Accurate Rate Limiter for RDMA NICs** (SIGCOMM 2024) | 是 | 未核实 | 部分 | RDMA NIC 快速可扩展限速器（NIC 数据面实现） |
| **Revisiting RDMA Reliability for Lossy Fabrics** (SIGCOMM 2025) | 是 | 未见 | 是 | 有损 Fabric 上的 RDMA 可靠性再设计 |
| **Hawkeye: Diagnosing RDMA Network Performance Anomalies with PFC Provenance** (SIGCOMM 2025) | 可选 | 未核实 | 否 | 基于 PFC 溯源的 RDMA 性能异常诊断 |
| **Unlocking Superior Performance in Reconfigurable Data Center Networks with Credit-Based Transport** (SIGCOMM 2025) | 是 | 未核实 | 是 | 可重构 DCN 的信用制传输 |
| **Orderlock: A New Type of Deadlock and its Implications on High Performance Network Protocol Design** (SIGCOMM 2025) | 可选 | 未见 | 是 | 新型死锁及其对高性能网络协议设计的影响 |
| **InfiniFlow: Decoupling Virtual Channel Scalability from Buffer Requirements in Lossless Datacenter Networks** (SIGCOMM 2026) | 是 | 未核实 | 是 | 无损 DCN 虚拟通道可扩展性与缓冲解耦 |
| **PSN-PATH: When Multipath RDMA Meets Lossy Networks** (SIGCOMM 2026) | 可选 | 未核实 | 是 | 多路径 RDMA 在有损网络中的可靠性/路径问题 |
| **OBM: Optimal Shared Packet Buffer Management in Switches** (SIGCOMM 2026) | 是 | 未核实 | 部分 | 交换机共享包缓冲管理 |
| **STORM: Enabling Traffic Scheduling for RDMA** (SIGCOMM 2026) | 是 | 未核实 | 是 | RDMA 流量调度 |
| **FlexPass: A Case for Flexible Credit-based Transport for Datacenter Networks** (EuroSys 2023) | 是 | 未核实 | 是 | 灵活信用制 DCN 传输（可编程交换机） |
| **Saba: Rethinking Datacenter Network Allocation from Application's Perspective** (EuroSys 2023) | 可选 | 未见 | 部分 | 应用视角的数据中心网络分配 |
| **Comprehensive Deadlock Prevention for GPU Collective Communication** (EuroSys 2025) | 可选 | 未核实 | 否 | GPU 集合通信死锁预防（协议/顺序调度） |
| **Occamy: A Preemptive Buffer Management for On-chip Shared-memory Switches** (EuroSys 2025) | 是 | 未见 | 是 | 片上共享内存交换机抢占式缓冲管理 |
| **REPS: Recycled Entropy Packet Spraying for Adaptive Load Balancing and Failure Mitigation** (EuroSys 2026) | 可选 | 有（github.com/tommasobo/REPS_EuroSys_Artifact） | 是 | 回收熵包喷洒，实现自适应 LB 与故障缓解 |
| **Enabling Packet Spraying over Commodity RNICs with In-Network Support** (EuroSys 2026) | 是 | 未核实 | 是 | 商用 RNIC + 网络内支持实现包喷洒 |
| **FLB: Fine-grained Load Balancing for Lossless Datacenter Networks** (ATC 2025) | 是 | 未核实 | 是 | 无损 DCN 细粒度负载均衡 |
| **A2TP: Aggregator-aware In-network Aggregation for Multi-tenant Learning** (EuroSys 2023) | 是 | 未核实 | 是 | 多租户学习的在网聚合 |
| **MTP: Transport for In-Network Computing** (NSDI 2025) | 是 | 未核实 | 是 | 面向在网计算的传输协议 |

---

### 4.5 负载均衡、多路径与路由

- 交换机侧/网络内支持的包喷洒、flowlet 方案通常硬件 `是`、协议 `是`；纯端主机或通信库层的方案（Ethereal、Hopper、CC 鲁棒性修复）硬件 `否/可选`。

| 论文（会议/年份） | 硬件 | 开源 | 改协议 | 说明 |
|---|---|---|---|---|
| **Network Load Balancing with In-network Reordering Support for RDMA** (SIGCOMM 2023) | 是 | 未核实 | 是 | 网络内重排序支持 RDMA 负载均衡 |
| **Halflife: An Adaptive Flowlet-based Load Balancer with Fading Timeout in DCNs** (EuroSys 2024) | 是 | 未见 | 是 | 自适应 flowlet LB（衰减超时）；在 Tofino P4 交换机 ingress 实现 |
| **SGLB: Scalable and Robust Global Load Balancing in Commodity AI Clusters** (SIGCOMM 2025) | 可选 | 未核实 | 部分 | 商用 AI 集群可扩展、鲁棒的全局负载均衡 |
| **Uniform-Cost Multi-Path Routing for Reconfigurable Data Center Networks** (SIGCOMM 2024) | 是 | 未核实 | 是 | 可重构 DCN 的均匀代价多路径路由 |
| **Capybara: Dynamic Load Balancing with Microsecond-Scale TCP Migration** (SIGCOMM 2026) | 可选 | 未核实 | 部分 | 微秒级 TCP 迁移动态 LB（端主机软件） |
| **OmniPath Ping: Active Network Measurement in the Era of Packet Spraying** (SIGCOMM 2026) | 可选 | 未核实 | 部分 | 包喷洒时代的主动网络测量 |
| **ParaLet: Network Load Balancing with Parallel Flowlets for AI Training Clusters** (NAIC 2024) | 可选 | 未见 | 是 | 面向 AI 训练集群的并行 flowlet 负载均衡 |
| **LAPS: Joint Load Balancing and Congestion Control on Unequal-cost Multi-path Data Center Networks** (NAIC 2025) | 可选 | 未核实 | 是 | 非等代价多路径上的 LB 与 CC 联合设计 |
| **Ethereal: Divide and Conquer Network Load Balancing in Large-Scale Distributed Training** (arXiv 2024) | 否 | 未核实 | 部分 | 通信库层流分割 LB，反对必须包喷洒 |
| **Hopper: Congestion-Aware Path Selection for Load Balancing in AI Clusters** (arXiv 2025) | 否 | 未核实 | 部分 | 纯主机侧 RDMA 拥塞感知路径选择，无需专用硬件或交换机改动 |
| **Making Congestion Control Robust to Per-Packet Load Balancing in Datacenters** (arXiv 2025) | 否 | 未核实 | 是 | 逐包 LB 下多类 CC 的吞吐坍塌建模与修复 |
| **Load Balancing for AI Training Workloads** (arXiv 2025) | 否 | 未核实 | 否 | AI 训练负载均衡分析 |

---

### 4.6 集合通信、通信调度与拥塞规避

- 本类是**硬件门槛最低、协议改动最少**的类别：绝大多数是通信库/算法/调度软件（硬件 `否`，协议 `否`）。
- 少数需要硬件或协议：在网聚合（Training Job Placement、Turbo、EPIC）、带内遥测（PReCCL）、光交换 scale-up（Harvest）、FPGA（ACCL+）、传输层改造（MLT）。

| 论文（会议/年份） | 硬件 | 开源 | 改协议 | 说明 |
|---|---|---|---|---|
| **TACCL: Guiding Collective Algorithm Synthesis using Communication Sketches** (NSDI 2023) | 否 | 有（github.com/microsoft/taccl） | 否 | 拓扑感知集合通信算法合成 |
| **SYNDICATE: Better Together: Jointly Optimizing ML Collective Scheduling and Execution Planning** (NSDI 2023) | 否 | 未核实 | 否 | 集合调度与执行计划联合优化 |
| **TopoOpt: Co-optimizing Network Topology and Parallelization Strategy for Distributed Training Jobs** (NSDI 2023) | 是 | 未核实 | 部分 | 拓扑与并行策略协同优化（需可定制网络） |
| **Swing: Short-cutting Rings for Higher Bandwidth Allreduce** (NSDI 2024) | 否 | 未核实 | 否 | 缩短环路的更高带宽 AllReduce |
| **Towards Domain-Specific Network Transport for Distributed DNN Training (MLT)** (NSDI 2024) | 可选 | 未核实 | 是 | 面向 DNN 训练的传输：无序遍历、梯度感知队列/丢弃、渐进恢复 |
| **Crux: GPU-Efficient Communication Scheduling for Deep Learning Training** (SIGCOMM 2024) | 否 | 未见（仅数据集 github.com/alibaba/alibaba-lingjun-dataset-2023） | 否 | GPU 高效通信调度（GPU intensity 感知路径/优先级调度） |
| **MCCS: A Service-based Approach to Collective Communication for Multi-Tenant Cloud** (SIGCOMM 2024) | 否 | 未见 | 否 | 多租户云集合通信服务化 |
| **Rethinking Machine Learning Collective Communication as a Multi-Commodity Flow Problem** (SIGCOMM 2024) | 否 | 未核实 | 否 | 将 ML 集合通信建模为多商品流 |
| **Accelerating Model Training in Multi-cluster Environments with Consumer-grade GPUs** (SIGCOMM 2024) | 可选 | 未核实 | 否 | 多集群 + 消费级 GPU 的训练加速 |
| **SyCCL: Exploiting Symmetry for Efficient Collective Communication Scheduling** (SIGCOMM 2025) | 否 | 有（github.com/aliyun/syccl） | 否 | 利用对称性做集合通信调度 |
| **ResCCL: Resource-Efficient Scheduling for Collective Communication** (SIGCOMM 2025) | 否 | 未核实 | 否 | 资源高效集合通信调度 |
| **Coflow Scheduling for LLM Training** (SIGCOMM 2025) | 否 | 未核实 | 否 | LLM 训练 Coflow 调度 |
| **AutoCCL: Automated Collective Communication Tuning for Accelerating Distributed and Parallel DNN Training** (NSDI 2025) | 否 | 有（github.com/gbxu/autoccl） | 否 | 集合通信自动调优 |
| **OptiReduce: Resilient and Tail-Optimal AllReduce for Distributed Deep Learning in the Cloud** (NSDI 2025) | 否 | 未核实 | 否 | 弹性、尾延迟最优的 AllReduce |
| **Efficient Direct-Connect Topologies for Collective Communications** (NSDI 2025) | 是 | 未核实 | 部分 | 面向集合通信的直连拓扑（需特定布线/光互连） |
| **FAST: An Efficient Scheduler for All-to-All GPU Communication** (NSDI 2026) | 否 | 未核实 | 否 | All-to-All GPU 通信调度（MoE、两层异构 Fabric、Incast） |
| **ForestColl: Throughput-Optimal Collective Communications on Heterogeneous Network Fabrics** (NSDI 2026) | 否 | 有（github.com/liangyuRain/ForestColl） | 否 | 异构网络 Fabric 上的吞吐最优集合通信 |
| **HeteCCL: Synthesizing Near-Optimal Collective Communication Schedules for Heterogeneous GPU Clusters** (NSDI 2026) | 否 | 未核实 | 否 | 异构 GPU 集群近最优集合调度 |
| **Efficient and Adaptable Overlapping for Computation and Communication via Signaling and Reordering** (EuroSys 2026) | 可选 | 未核实 | 否 | 通过信号与重排实现计算通信重叠 |
| **Concerto: Automatic Communication Optimization and Scheduling for Large-Scale Deep Learning** (ASPLOS 2025) | 否 | 未核实 | 否 | 大规模深度学习通信自动优化与调度 |
| **TCCL: Discovering Better Communication Paths for PCIe GPU Clusters** (ASPLOS 2024) | 可选 | 未核实 | 否 | PCIe GPU 集群集合通信路径发现 |
| **Centauri: Enabling Efficient Scheduling for Communication-Computation Overlap in Large Model Training via Communication Partitioning** (ASPLOS 2024) | 否 | 未核实 | 否 | 通信切分实现计算通信重叠调度 |
| **T3: Transparent Tracking & Triggering for Fine-grained Overlap of Compute & Collectives** (ASPLOS 2024) | 可选 | 未核实 | 否 | 计算与集合通信细粒度重叠（利用 GPU 同步/计数器） |
| **Training Job Placement in Clusters with Statistical In-Network Aggregation** (ASPLOS 2024) | 是 | 未核实 | 部分 | 统计在网聚合下的训练作业放置（需在网聚合交换机） |
| **FarSkip-Collective: Unhobbling Blocking Communication in Mixture of Experts Models** (MLSys 2026) | 否 | 未核实 | 否 | MoE 阻塞通信优化 |
| **TokenWeave: Efficient Compute-Communication Overlap for Distributed LLM Inference** (MLSys 2026) | 可选 | 未核实 | 否 | 分布式 LLM 推理计算通信重叠 |
| **NEST: Network- and Memory-Aware Device Placement for Distributed Deep Learning** (MLSys 2026) | 否 | 未核实 | 否 | 网络与内存感知的设备放置 |
| **COMET: Fine-grained Computation-communication Overlapping for Mixture-of-Experts** (MLSys 2025) | 否 | 有（github.com/bytedance/flux） | 否 | MoE 细粒度计算通信重叠（开源在 bytedance/flux） |
| **TileLink: Generating Efficient Compute-Communication Overlapping Kernels using Tile-Centric Primitives** (MLSys 2025) | 可选 | 未核实 | 否 | 计算通信重叠 kernel 生成 |
| **ACCL+: An FPGA-Based Collective Engine for Distributed Applications** (OSDI 2024) | 是 | 未核实 | 否 | FPGA 集合通信引擎 |
| **Syncopate: Efficient Multi-GPU AI Kernels via Automatic Chunk-Centric Compute-Communication Overlap** (OSDI 2026) | 可选 | 未核实 | 否 | 自动分块的计算通信重叠 |
| **Mycroft: Tracing Dependencies in Collective Communication Towards Reliable LLM Training** (SOSP 2025) | 否 | 未核实 | 否 | 集合通信依赖追踪与可靠性 |
| **Mercury: Unlocking Multi-GPU Operator Optimization for LLMs via Remote Memory Scheduling** (SOSP 2025) | 可选 | 未核实 | 否 | 远程内存调度优化多 GPU 算子 |
| **PReCCL: Performant and Resilient Collective Communication via Integrated Inband Telemetry and Workload Reallocation** (SIGCOMM 2026) | 可选 | 未核实 | 部分 | 带内遥测 + 负载重分配的弹性集合通信 |
| **Theseus: Runtime-Adaptive GPU Collective Communication with Hot-Swappable Schedules** (SIGCOMM 2026) | 否 | 未核实 | 否 | 运行时自适应、可热切换的集合调度 |
| **OptCCL: Scalable Synthesis of Optimal Collective Communication Algorithms** (SIGCOMM 2026) | 否 | 未核实 | 否 | 可扩展的最优集合通信算法合成 |
| **ZipCCL: Efficient Lossless Data Compression of Communication Collectives for Accelerating LLM Training** (SIGCOMM 2026) | 否 | 未核实 | 否 | 集合通信数据无损压缩 |
| **DynamiQ: Accelerating Gradient Synchronization using Compressed Multi-hop All-reduce** (SIGCOMM 2026) | 否 | 未核实 | 否 | 压缩多跳 AllReduce 加速梯度同步 |
| **Trivance: Latency-Optimal AllReduce by Shortcutting Multiport Networks** (SIGCOMM 2026) | 否 | 未核实 | 否 | 多端口网络捷径 AllReduce（拓扑感知算法） |
| **UBEP: Re-architecting Expert Parallelism Communication Library for Production Superpods** (SIGCOMM 2026) | 可选 | 未见 | 否 | 生产 Superpod 专家并行通信库 |
| **EPIC: Abstraction and Polymorphism of In-Network Collectives on Ethernet** (SIGCOMM 2026) | 是 | 未核实 | 是 | 以太网在网集合通信抽象（可编程交换机） |
| **Balancing and Beyond: Communication-Centric Optimizations in Expert Parallelism** (SIGCOMM 2026) | 否 | 未核实 | 否 | 专家并行中的通信中心优化 |
| **LEVELLER: Fair Communication Scheduling via Progress-Rate Awareness in Multi-Tenant Training Clusters** (SIGCOMM 2026) | 否 | 未核实 | 否 | 多租户训练集群公平通信调度 |
| **MonkeyTree: Near-Minimal Congestion for Multi-tenant Training via Migration** (SIGCOMM 2026) | 可选 | 未核实 | 否 | 多租户训练通过迁移实现近最小拥塞 |
| **Turbo: Efficiently Serving Long-Context Large Language Models with In-Network Aggregation** (SIGCOMM 2026) | 是 | 未核实 | 是 | 在网聚合服务长上下文 LLM |
| **Harvest: Adaptive Photonic Switching Schedules for Collective Communication in Scale-up Domains** (SIGCOMM 2026) | 是 | 未核实 | 部分 | scale-up 域集合通信的自适应光子交换调度 |
| **Accelerating Collective Communication in Data Parallel Training across Deep Learning Frameworks** (NSDI 2022) | 否 | 未核实 | 否 | 跨深度学习框架的数据并行集合通信加速 |

---

### 4.7 在网计算、SmartNIC 与可编程数据面

- 本类**全部依赖特定可编程硬件**（P4 交换机、SmartNIC/DPU、FPGA、支持 RDMA 原子操作的 RNIC 等），硬件基本为 `是`；协议/数据面改动为 `是` 或 `部分`；生产系统代码多不公开。

| 论文（会议/年份） | 硬件 | 开源 | 改协议 | 说明 |
|---|---|---|---|---|
| **NetRPC: Enabling In-Network Computation in Remote Procedure Calls** (NSDI 2023) | 是 | 未核实 | 是 | 在网计算加速 RPC（可编程交换机） |
| **ExoPlane: An Operating System for On-Rack Switch Resource Augmentation** (NSDI 2023) | 是 | 未核实 | 是 | 机架交换机资源增强 OS |
| **Horus: Granular In-Network Task Scheduler for Cloud Datacenters** (NSDI 2024) | 是 | 未核实 | 是 | 细粒度在网任务调度 |
| **SwitchVM: Multitenant In-Network Acceleration with SwitchVM** (NSDI 2024) | 是 | 未核实 | 是 | 多租户在网加速 |
| **ClickINC: In-network Computing as a Service in Heterogeneous Programmable Data-center Networks** (SIGCOMM 2023) | 是 | 未核实 | 是 | 异构可编程 DCN 的在网计算服务化 |
| **Direct Telemetry Access** (SIGCOMM 2023) | 是 | 未核实 | 是 | 直接遥测访问（可编程交换机） |
| **OmniWindow: A General and Efficient Window Mechanism Framework for Network Telemetry** (SIGCOMM 2023) | 是 | 未核实 | 是 | 通用窗口机制网络遥测框架 |
| **Unlocking ECMP Programmability for Precise Traffic Control** (NSDI 2025) | 是 | 未核实 | 是 | 可编程 ECMP 精确流量控制 |
| **Enabling Portable and High-Performance SmartNIC Programs with Alkali** (NSDI 2025) | 是 | 未核实 | 否 | 可移植高性能 SmartNIC 编程框架 |
| **Conspirator: SmartNIC-Aided Control Plane for Distributed ML Workloads** (ATC 2024) | 是 | 未核实 | 部分 | SmartNIC 辅助分布式 ML 控制面 |
| **Nezha: SmartNIC-based Virtual Switch Load Sharing** (SIGCOMM 2025) | 是 | 未核实 | 是 | 基于 SmartNIC 的虚拟交换负载分担 |
| **CEIO: A Cache-Efficient Network I/O Architecture for NIC-CPU Data Paths** (SIGCOMM 2025) | 是 | 未核实 | 部分 | NIC-CPU 数据通路的高缓存效率 I/O 架构 |
| **Albatross: A Containerized Cloud Gateway Platform with FPGA-accelerated Packet-level Load Balancing** (SIGCOMM 2025) | 是 | 未核实 | 是 | FPGA 加速包级负载均衡的云网关平台 |
| **Pegasus: A Universal Framework for Scalable Deep Learning Inference on the Dataplane** (SIGCOMM 2025) | 是 | 未核实 | 是 | 数据面可扩展深度学习推理框架 |
| **Spillway: Orchestrating DPU and Host into a Unified vSwitching Fabric** (SIGCOMM 2026) | 是 | 未核实 | 是 | DPU + 主机统一 vSwitch Fabric |
| **FARLock: Asymmetric RDMA Locking Made Fair** (OSDI 2026) | 是 | 未核实 | 是 | 非对称 RDMA 原子锁公平性 |
| **Tai Chi: A General High-Efficiency Scheduling Framework for SmartNICs in Hyperscale Clouds** (SOSP 2025) | 是 | 未核实 | 否 | 超大规模云 SmartNIC 调度框架 |
| **Gigaflow: Pipeline-Aware Sub-Traversal Caching for Modern SmartNICs** (ASPLOS 2025) | 是 | 未核实 | 部分 | SmartNIC 流水线感知缓存 |
| **Wave: Offloading Resource Management to SmartNIC Cores** (ASPLOS 2025) | 是 | 未核实 | 否 | 将资源管理卸载到 SmartNIC 核心 |
| **TNIC: A Trusted NIC Architecture** (ASPLOS 2025) | 是 | 未见 | 是 | 可信 NIC 架构 |
| **SG-IOV: Socket-Granular I/O Virtualization for SmartNIC-Based Container Networks** (ASPLOS 2026) | 是 | 未核实 | 部分 | 面向 SmartNIC 容器网络的 socket 粒度 I/O 虚拟化 |
| **Disentangling the Dual Role of NIC Receive Rings** (OSDI 2025) | 是 | 未核实 | 部分 | NIC 接收环双重角色分析/优化 |
| **CoPilotIO: CPU as a Co-Pilot for GPU I/O to Free GPU Compute** (OSDI 2026) | 是 | 未核实 | 部分 | CPU 协同 GPU I/O（NIC/PCIe 数据通路） |
| **FpgaNIC: An FPGA-based Versatile 100Gb SmartNIC for GPUs** (ATC 2022) | 是 | 未核实 | 是 | GPU 用 FPGA SmartNIC |
| **KRCORE: A Microsecond-scale RDMA Control Plane for Elastic Computing** (ATC 2022) | 是 | 未核实 | 是 | 微秒级 RDMA 控制面 |
| **PeRF: Preemption-enabled RDMA Framework** (ATC 2024) | 是 | 未核实 | 是 | 抢占式 RDMA 框架（需 RNIC 支持） |
| **OSMOSIS: Enabling Multi-Tenancy in Datacenter SmartNICs** (ATC 2024) | 是 | 未核实 | 部分 | SmartNIC 多租户隔离 |
| **Tectonic-Shift: A Composite Storage Fabric for Large-Scale ML Training** (ATC 2023) | 是 | 未见 | 是 | 大规模 ML 训练复合存储 Fabric |
| **Designing Transport-Level Encryption for Datacenter Networks** (SIGCOMM 2025) | 是 | 未核实 | 是 | DCN 传输层加密（NIC 硬件卸载） |

---

### 4.8 遥测、诊断与可观测性

- 本类大多**不强制新硬件**，但依赖现有可观测性能力（交换机计数器/INT/镜像、NIC 计数器、eBPF、GPU 日志）；协议一般为 `否`，少数需要协议级遥测扩展（`部分`）。
- 与 AI 集群强相关的是 Holmes（NSDI'25）、FLARE（NSDI'26）、R-Pingmesh（SIGCOMM'24）、Hawkeye（SIGCOMM'25，列于 4.4）、SkeletonHunter（SIGCOMM'25，列于 4.2）、FabricPerf（SIGCOMM'26，列于 4.2）。

| 论文（会议/年份） | 硬件 | 开源 | 改协议 | 说明 |
|---|---|---|---|---|
| **Holmes: Localizing Irregularities in LLM Training with Mega-scale GPU Clusters** (NSDI 2025) | 可选 | 未核实 | 否 | 万卡 GPU 集群 LLM 训练异常定位 |
| **FLARE: Anomaly Diagnostics for Divergent LLM Training in GPU Clusters of Thousand-Plus Scale** (NSDI 2026) | 可选 | 未核实 | 否 | 千卡以上 LLM 训练发散异常诊断 |
| **Söze: One Network Telemetry Is All You Need for Per-flow Weighted Bandwidth Allocation at Scale** (OSDI 2025) | 可选 | 未核实 | 部分 | 网络遥测驱动的流级加权带宽分配 |
| **R-Pingmesh: A Service-Aware RoCE Network Monitoring and Diagnostic System** (SIGCOMM 2024) | 可选 | 未核实 | 否 | 服务感知 RoCE 网络监控诊断 |
| **RD-Probe: Scalable Monitoring With Sufficient Coverage In Complex Datacenter Networks** (SIGCOMM 2024) | 可选 | 未核实 | 否 | 复杂 DCN 的可扩展监控覆盖 |
| **m3: Accurate Flow-Level Performance Estimation using Machine Learning** (SIGCOMM 2024) | 可选 | 未核实 | 否 | ML 流级性能估计 |
| **Fathom: Understanding Datacenter Application Network Performance** (SIGCOMM 2023) | 可选 | 未核实 | 否 | 数据中心应用网络性能理解（eBPF 等） |
| **Hostping: Diagnosing Intra-host Network Bottlenecks in RDMA Servers** (NSDI 2023) | 可选 | 未核实 | 否 | RDMA 服务器主机内瓶颈诊断 |
| **Collie: Finding Performance Anomalies in RDMA Subsystems** (NSDI 2022) | 可选 | 未核实 | 否 | RDMA 子系统性能异常发现 |
| **Anytest: Localizing the Root Cause of Hardware Transport Performance Anomalies** (SIGCOMM 2026) | 可选 | 未核实 | 否 | 硬件传输性能异常根因定位 |
| **The Abstention Protocol: RCA for Clos Fabrics (Operational Systems)** (OSDI 2026) | 可选 | 未核实 | 否 | Clos Fabric 根因分析（运营系统） |
| **Understanding Host Network Stack Latency** (SIGCOMM 2026) | 可选 | 未核实 | 否 | 主机网络栈时延理解 |
| **Reasoning about Network Traffic Load Property at Production Scale** (NSDI 2024) | 可选 | 未核实 | 否 | 生产规模流量负载性质推理 |
| **Netcastle: Network Infrastructure Testing At Scale** (NSDI 2024) | 可选 | 未核实 | 否 | 大规模网络基础设施测试 |
| **Loom: Efficient Capture and Querying of High-Frequency Telemetry** (SOSP 2025) | 可选 | 未核实 | 否 | 高频遥测采集与查询 |

---

### 4.9 光交换、可重构网络与拓扑

- 本类**硬件门槛最高**：基本都需要 OCS/光交换、微秒级光路切换或可重构布线（硬件 `是`）。
- 协议上分两类：纯架构/测量/愿景类可不动协议；传输/路由/调度配合类需改协议或路由（`是/部分`）。

| 论文（会议/年份） | 硬件 | 开源 | 改协议 | 说明 |
|---|---|---|---|---|
| **Jupiter Evolving: Transforming Google's Datacenter Network via Optical Circuit Switches and Software-Defined Networking** (SIGCOMM 2022) | 是 | 未见 | 是 | Google 用 OCS + SDN 演进数据中心网络 |
| **Time-division TCP for Reconfigurable Data Center Networks** (SIGCOMM 2022) | 是 | 未核实 | 是 | 可重构 DCN 的时间分割 TCP（TDTCP） |
| **Lightwave Fabrics: At-Scale Optical Circuit Switching for Datacenter and Machine Learning Systems** (SIGCOMM 2023) | 是 | 未见 | 部分 | 大规模 OCS 光交换用于 DC 与 ML 系统 |
| **NegotiaToR: Towards A Simple Yet Effective On-demand Reconfigurable Datacenter Network** (SIGCOMM 2024) | 是 | 未核实 | 是 | 按需可重构 DCN |
| **Shale: A Practical, Scalable Oblivious Reconfigurable Network** (SIGCOMM 2024) | 是 | 未核实 | 是 | 可扩展 oblivious 可重构网络 |
| **Realizing RotorNet: Toward Practical Microsecond Scale Optical Networking** (SIGCOMM 2024) | 是 | 未见 | 部分 | RotorNet 微秒级光网络实用化 |
| **Semi-Oblivious Reconfigurable Datacenter Networks** (HotNets 2024) | 是 | 未见 | 否 | 半 oblivious 可重构 DCN（立场/架构） |
| **A case for server-scale photonic connectivity** (HotNets 2024) | 是 | 未见 | 否 | 服务器级光子连接（立场） |
| **Chronos: Prescheduled Circuit Switching for LLM Training** (NAIC 2025) | 是 | 未核实 | 部分 | 面向 LLM 训练的预调度电路交换 |
| **OpenOptics: Enabling Open Research and Implementation of Optical Data Center Networks** (NSDI 2026) | 是 | 未核实 | 部分 | 开放光 DCN 研究平台（硬件原型 + 软件栈） |
| **SyncWise: Error-Aware Time Synchronization for Reconfigurable Data Center Networks** (NSDI 2026) | 是 | 未核实 | 部分 | 可重构 DCN 的误差感知时间同步 |

> 注：可重构 DCN 还有多篇论文（如 `Reconfigurable Torus Fabrics for Multi-tenant ML`、`MixNet`、`InfiniteHBD`、`Harvest`、`Opus`、`Uniform-Cost Multi-Path Routing for Reconfigurable DCNs`、`Unlocking Superior Performance ... Credit-Based Transport`、`RDC` 等）已按主类归入 4.2 / 4.4 / 4.5 / 4.6，可交叉参考。

---

### 4.10 作业调度、流量工程与拥塞感知

- 本类以控制面/调度器/流量工程软件为主，**硬件多为 `否/可选`**，协议多为 `否/部分`（路由/TE 权重调整，不一定要改线协议）。
- 与拥塞直接相关：CASSINI（网络感知调度）、GeoOrchestra、LEVELLER（已归 4.6）、MonkeyTree（已归 4.6）、Coflow Scheduling（已归 4.6）、Quantifying Job Placement and Routing。

| 论文（会议/年份） | 硬件 | 开源 | 改协议 | 说明 |
|---|---|---|---|---|
| **Multi-Resource Interleaving for Deep Learning Training** (SIGCOMM 2022) | 否 | 未核实 | 否 | 深度学习训练多资源交错调度 |
| **CASSINI: Network-Aware Job Scheduling in Machine Learning Clusters** (NSDI 2024) | 可选 | 未核实 | 否 | 网络感知 ML 集群作业调度，减少拥塞 |
| **MAST: Global Scheduling of ML Training across Geo-Distributed Datacenters at Hyperscale** (OSDI 2024) | 否 | 未核实 | 否 | 跨地理分布式 DC 的 ML 训练全局调度 |
| **Shockwave: Fair and Efficient Cluster Scheduling for Dynamic Adaptation in Machine Learning** (NSDI 2023) | 否 | 未核实 | 否 | ML 集群公平高效调度 |
| **Lyra: Elastic Scheduling for Deep Learning Clusters** (EuroSys 2023) | 否 | 未核实 | 否 | 深度学习集群弹性调度 |
| **SiloD: A Co-design of Caching and Scheduling for Deep Learning Clusters** (EuroSys 2023) | 否 | 未核实 | 否 | 缓存与调度协同设计 |
| **GeoOrchestra: Orchestrating Heterogeneous Geo-Distributed Training with Network-Aware Scheduling** (SIGCOMM 2026) | 否 | 未核实 | 否 | 网络感知的地理分布式训练编排 |
| **Quantifying the Impact of Job Placement and Routing on Network Efficiency in AI Clusters** (NAIC 2025) | 否 | 未核实 | 否 | 作业放置与路由对 AI 集群网络效率的影响 |
| **A Fast Solver-Free Algorithm for Traffic Engineering in Large-Scale Data Center Network** (NSDI 2026) | 否 | 未核实 | 部分 | 大规模 DCN 无求解器 TE |
| **Geminet: Learning the Duality-based Topology-Agnostic Update Operator for Lightweight Traffic Engineering in Changing Topologies** (NSDI 2026) | 否 | 未核实 | 部分 | 拓扑变化下轻量 TE |
| **PreTE: Traffic Engineering with Predictive Failures** (SIGCOMM 2025) | 否 | 未核实 | 部分 | 预测故障的 TE |
| **RedTE: Mitigating Subsecond Traffic Bursts with Real-time and Distributed Traffic Engineering** (SIGCOMM 2024) | 可选 | 未核实 | 部分 | 亚秒级突发实时分布式 TE |
| **Hattrick: Solving Multi-Class TE using Neural Models** (SIGCOMM 2025) | 否 | 未核实 | 部分 | 神经网络多类 TE |
| **Centralium: A Hybrid Route-Planning Framework for Large-Scale Data Center Network Migrations** (SIGCOMM 2025) | 否 | 未见 | 部分 | 大规模 DCN 迁移路由规划 |
| **Turbo: Efficient Communication Framework for Large-scale Data Processing Cluster** (SIGCOMM 2024) | 否 | 未核实 | 否 | 大规模数据处理集群通信框架 |
| **Suika: Efficient and High-quality Re-scheduling of 3D-parallelized LLM Training Jobs in Shared Clusters** (EuroSys 2026) | 否 | 未核实 | 否 | 3D 并行 LLM 训练作业重调度 |
| **HetAuto: Cross-Cluster Auto-Parallelism for Heterogeneous Distributed Training** (EuroSys 2026) | 否 | 未核实 | 否 | 异构分布式训练跨集群自动并行 |
| **HARP: Orchestrating Automated Parallel Training on Heterogeneous GPU Clusters** (EuroSys 2026) | 否 | 未核实 | 否 | 异构 GPU 集群自动并行训练 |
| **SkyWalker: A Locality-Aware Cross-Region Load Balancer for LLM Inference** (EuroSys 2026) | 否 | 未核实 | 否 | 跨区域 LLM 推理的局部性感知负载均衡 |
| **FlexPipe: Adapting Dynamic LLM Serving Through Inflight Pipeline Refactoring in Fragmented Serverless Clusters** (EuroSys 2026) | 否 | 未核实 | 否 | 碎片化 Serverless 集群 LLM 服务流水线重构 |
| **The Cost of Going Wide: LLM Training across Geo-Distributed GPU Networks** (arXiv 2026) | 否 | 未核实 | 否 | 地理分布式 GPU 网络 LLM 训练成本分析 |

---

### 4.11 研讨会/短文（SIGCOMM NAIC / APNet）

| 论文（会议/年份） | 硬件 | 开源 | 改协议 | 说明 |
|---|---|---|---|---|
| **Congestion Control for AI Workloads with Message-Level Signaling** (APNet 2025) | 可选 | 未核实 | 是 | 针对 per-packet LB 导致流级信号失真，提出消息级拥塞信号 |
| **TCCL: Co-optimizing Collective Communication and Traffic Routing for GPU-centric Clusters** (NAIC 2024) | 否 | 未核实 | 部分 | GPU 集群集合通信与流量路由协同优化（注意与 ASPLOS'24 同名 TCCL 不同） |
| **Reconfigurability within Collective Communication Algorithms** (NAIC 2025) | 否 | 未核实 | 否 | 集合通信算法内部的可重构性 |
| **Sparse Collectives: Exploiting Data Sparsity to Improve Communication Efficiency** (NAIC 2025) | 否 | 未核实 | 否 | 利用数据稀疏性提升集合通信效率 |
| **NSX: Large-Scale Network Simulation on an AI Server** (NAIC 2025) | 否 | 未核实 | 否 | 在 AI 服务器上做大规模网络仿真 |
| **Simulating LLM training workloads for heterogeneous compute and network infrastructure** (NAIC 2025) | 否 | 未核实 | 否 | 异构算网下的 LLM 训练负载仿真 |
| **LIFT: Automating Symbolic Execution Optimization with Large Language Models for AI Networks** (NAIC 2025) | 否 | 未核实 | 否 | 用 LLM 优化 AI 网络符号执行 |

> `ParaLet`、`LAPS`、`Chronos`、`Quantifying the Impact of Job Placement...` 等 NAIC 论文已分别归入 4.5 / 4.9 / 4.10，避免重复。

### 4.12 期刊/其他会议与综述

| 论文（会议/年份） | 硬件 | 开源 | 改协议 | 说明 |
|---|---|---|---|---|
| **PC4: Precision Collective Communication Congestion Control for AI Cluster** (INFOCOM 2025) | 可选 | 未核实 | 是 | 面向 AI 集群的精确集合通信拥塞控制 |
| **Taurus: Towards A High-Performance and Generic Congestion Control Framework for Datacenter Networks** (CoNEXT 2025) | 是 | 未核实 | 是 | 软硬件协同的通用 CC 框架（含主机拥塞） |
| **FACC: Rate-adaptive RDMA Congestion Control for AI Clusters** (Journal of Cloud Computing 2025) | 是 | 未核实 | 是 | 交换机驱动的速率自适应 RDMA CC |
| **Computing-State Driven Proactive Congestion Control for AI Cluster Interconnect Networks** (IEEE TNSM 2026) | 可选 | 未核实 | 是 | 计算状态驱动的主动拥塞控制 |
| **P-PFC: Reducing Tail Latency with Predictive PFC in Lossless Data Center Networks** (补充) | 是 | 未核实 | 部分 | 预测式 PFC 降低尾延迟 |
| **End-to-end Congestion Control in Datacenter Networks: A Survey** (Frontiers of Computer Science 2025) | 否 | — | 否 | DCN 端到端 CC 综述 |
| **A Survey of In-Network Systems for Intelligent, High-Performance AI** (arXiv 2025) | 否 | — | 否 | AI 在网系统综述 |
| **High-speed Networking for Giga-Scale AI Factories** (arXiv 2026) | 否 | — | 否 | 千兆级 AI 工厂高速网络综述 |
| **Towards Scale-Up Networking: Challenges and Open Problems** (arXiv 2026) | 否 | — | 否 | scale-up 网络挑战与开放问题 |
| **ML-for-ML** (arXiv 2026) | 否 | — | 否 | ML 系统与网络交叉综述（含 CC、网络感知调度） |
| **Efficient Training of Large Language Models on Distributed Infrastructures: A Survey** (arXiv 2024) | 否 | — | 否 | 分布式 LLM 训练系统综述 |

### 4.13 arXiv 预印本与工业报告（强相关补充）

| 论文（会议/年份） | 硬件 | 开源 | 改协议 | 说明 |
|---|---|---|---|---|
| **REACT: Tuning Collective Patterns to Alleviate Congestion in Shared AI Clusters** (arXiv 2026) | 否 | 未核实 | 否 | 在通信库层动态调整集合通信模式，缓解共享 AI 集群拥塞 |
| **FASTFLOW: Flexible Adaptive Congestion Control for High-Performance Datacenters** (arXiv 2024) | 可选 | 未核实 | 是 | 面向 RoCE 的灵活自适应 CC |
| **C4: Boosting Large-scale Parallel Training Efficiency with C4** (arXiv 2024) | 否 | 未核实 | 否 | 通信驱动训练优化框架 |
| **UltraSim: Simulating Large-Scale AI Clusters at Packet Level on GPUs** (arXiv 2026) | 否 | 未核实 | 否 | GPU 上的包级 AI 集群仿真 |
| **QueueRecall: Host-Side Issuance Frontiers for RoCE-Class GPU Fabrics** (arXiv 2026) | 可选 | 未核实 | 是 | RoCE GPU Fabric 主机侧发送边界/流控 |
| **ICCL: An Efficient, Reliable and Observable Collective Communication Library in Large-scale GPU Training Clusters** (arXiv 2025) | 可选 | 未核实 | 否 | 大规模 GPU 训练集合通信库 |
| **BandPilot: Toward Performance- and Contention-Aware GPU Dispatching in AI Clusters** (arXiv 2025) | 否 | 未核实 | 否 | 性能与竞争感知的 GPU 调度 |
| **TRANSIT: Transparent Scale-in for Multi-Node LLM Training** (arXiv 2026) | 可选 | 未核实 | 否 | 多节点 LLM 训练透明 scale-in |
| **Collective Communication for 100k+ GPUs** (arXiv 2025) | 是 | 未见 | 部分 | Meta 十万卡集合通信栈 |
| **Fire-Flyer AI-HPC: A Cost-Effective Software-Hardware Co-Design for Deep Learning** (arXiv 2024) | 是 | 未见 | 部分 | 低成本软硬协同 AI-HPC（含网络设计） |
| **Rail-only: A Low-Latency High-Bandwidth Network for Large-Scale Distributed Training** (arXiv 2023) | 是 | 未核实 | 部分 | 只保留 rail 的训练网络拓扑 |
| **Insights into DeepSeek-V3: Scaling Challenges and Reflections on Hardware for AI Architectures** (arXiv 2025) | 是 | — | 否 | 多平面 Fat-Tree 与 MoE 硬件协同经验 |
| **Building Meta's GenAI Infrastructure** (Meta Engineering 2024) | 是 | 未见 | 部分 | 两个 24k GPU 集群（RoCE 与 InfiniBand）实践 |
| **The Llama 3 Herd of Models** (arXiv 2024) | 是 | 未见 | 部分 | 16k GPU 基础设施、网络与集合通信经验 |

> 已在 4.5 列出的 arXiv 工作（`Ethereal`、`Hopper`、`Making Congestion Control Robust to Per-Packet Load Balancing`、`Load Balancing for AI Training Workloads`）不再重复。

---

## 五、开源代码核实结果

> 核实方式：GitHub 仓库搜索 API（按论文名/关键词匹配仓库名、描述、README）+ 仓库详情 API 确认；核实日期 2026-12-26。  
> 未列入下表的论文：多数在检索中未找到明确对应的公开仓库，统一标为 `未见` 或 `未核实`；这不代表一定没有代码（artifact 可能托管在 Zenodo、ACM DL、作者主页或高校镜像）。

| 论文 | 会议/年份 | 公开仓库 | 说明 |
|---|---|---|---|
| TACCL | NSDI 2023 | https://github.com/microsoft/taccl | 官方实现（Microsoft） |
| Revisiting Congestion Control for Lossless Ethernet (ACC) | NSDI 2024 | https://github.com/WonderCharlie/ACC | 作者仓库；含 ACC/DCQCN 的 SoftRoCE 内核实现（RXE） |
| AutoCCL | NSDI 2025 | https://github.com/gbxu/autoccl | 仓库描述明确标注 `[NSDI25] AutoCCL` |
| SyCCL | SIGCOMM 2025 | https://github.com/aliyun/syccl | 阿里云组织仓库，名称与论文一致 |
| ForestColl | NSDI 2026 | https://github.com/liangyuRain/ForestColl | 作者仓库，名称一致 |
| MSCCL++ | ASPLOS 2026 | https://github.com/microsoft/mscclpp | 官方实现（Microsoft） |
| FuseLink | OSDI 2025 | https://github.com/axio-project/FuseLink | 仓库描述：Efficient GPU communication over multiple NICs |
| RoCE BALBOA | OSDI 2026 | https://github.com/fpgasystems/BALBOA_AE | 官方 artifact（OSDI '26 BALBOA RDMA stack） |
| UCCL-Tran | OSDI 2026 | https://github.com/uccl-project/uccl | UCCL 主仓库（collectives/P2P/EP/传输层）；对应论文模块需在仓库内确认 |
| REPS | EuroSys 2026 | https://github.com/tommasobo/REPS_EuroSys_Artifact | 官方 artifact |
| COMET | MLSys 2025 | https://github.com/bytedance/flux | COMET 已开源并集成在 bytedance/flux |
| Crux | SIGCOMM 2024 | https://github.com/alibaba/alibaba-lingjun-dataset-2023 | **仅数据集开源**；系统实现（CoCoLib + Crux daemon）未见公开 |

**检索到线索但未能确认完整代码的若干项：**

- **OptiReduce (NSDI 2025)**：存在 `OptiReduce/optireduce.github.io` 等项目页/配置仓库，但未确认核心实现仓库。
- **Mutant (NSDI 2025)**：作者组（nrg-slu）GitHub 组织可能包含相关代码，未定位到明确对应仓库。
- **Halflife (EuroSys 2024)**：论文在 Tofino P4 上实现，但未检索到公开 P4 代码。
- **Hopper (arXiv 2025)**：论文明确“无需专用硬件或交换机改动”，但未检索到公开代码。
- **REACT (arXiv 2026)**：未检索到公开代码。

**检索局限**：GitHub 搜索对“论文缩写 + 关键词”较敏感，部分仓库名与论文名不一致（例如项目名、内部代号）会漏检；`未核实` 的 218 篇中可能仍有可获取的 artifact。

---

## 六、统计与工程选型建议

### 6.1 总体分布（319 篇）

| 维度 | 取值 | 数量 | 占比 |
|---|---|---|---|
| 硬件支持 | 否 | 99 | 31% |
| | 可选 | 94 | 29% |
| | 是 | 126 | 40% |
| 开源代码 | 有（已核实） | 11 | 3% |
| | 未见 | 83 | 26% |
| | 未核实 | 218 | 68% |
| | 不适用（综述） | 7 | 2% |
| 修改协议 | 否 | 136 | 43% |
| | 部分 | 63 | 20% |
| | 是 | 120 | 38% |

### 6.2 分类分布

| 类别 | 篇数 | 硬件 否/可选/是 | 改协议 否/部分/是 | 特征 |
|---|---|---|---|---|
| 4.1 立场、愿景、测量 | 29 | 12 / 6 / 11 | 15 / 2 / 12 | 多为分析/愿景，硬件与协议要求低；涉及新机制者除外 |
| 4.2 生产系统、AI Fabric | 55 | 4 / 23 / 28 | 21 / 17 / 17 | 高度依赖定制硬件/拓扑，代码基本不公开 |
| 4.3 拥塞控制算法 | 45 | 16 / 18 / 11 | 6 / 3 / 36 | 几乎都要改传输层/NIC CC 行为 |
| 4.4 流控、PFC、无损 | 23 | 0 / 6 / 17 | 2 / 5 / 16 | 硬件与协议改动比例最高之一 |
| 4.5 负载均衡/多路径 | 12 | 4 / 5 / 3 | 1 / 5 / 6 | 交换机/网络内支持或主机侧流调度 |
| 4.6 集合通信/调度 | 47 | 28 / 12 / 7 | 39 / 5 / 3 | 最适合纯软件落地，开源相对最多（5 个已核实） |
| 4.7 在网计算、SmartNIC | 29 | 0 / 0 / 29 | 3 / 7 / 19 | 全部依赖可编程硬件 |
| 4.8 遥测与诊断 | 15 | 0 / 15 / 0 | 14 / 1 / 0 | 依赖现有可观测性能力，一般不改协议 |
| 4.9 光交换/可重构 | 11 | 0 / 0 / 11 | 2 / 5 / 4 | 全部依赖光/可重构硬件 |
| 4.10 调度、TE | 21 | 19 / 2 / 0 | 15 / 6 / 0 | 软件控制面为主，不改线协议 |
| 4.11 Workshop | 7 | 6 / 1 / 0 | 5 / 1 / 1 | 以仿真/算法/早期系统为主 |
| 4.12 期刊/综述 | 11 | 6 / 2 / 3 | 6 / 1 / 4 | 含 6 篇综述/立场 |
| 4.13 arXiv/工业报告 | 14 | 4 / 4 / 6 | 7 / 5 / 2 | 生产基础设施与预印本 |

### 6.3 按落地门槛选论文

**① 纯软件、不改协议、最先能试（推荐入门）**

- 集合通信/调度：TACCL、COMET、AutoCCL、ForestColl、SyCCL、MSCCL++、Crux、Concerto、FAST、HeteCCL、Theseus、OptCCL、LEVELLER。
- 诊断/分析：Holmes、FLARE、R-Pingmesh、Collie、Hostping、m3、Congestion Patterns in a Large-scale RDMA Datacenter。
- 调度/TE：CASSINI、MAST、Coflow Scheduling for LLM Training、GeoOrchestra、MonkeyTree、REACT。
- 代码可复用的优先项：TACCL、COMET、AutoCCL、ForestColl、SyCCL、MSCCL++、FuseLink、UCCL。

**② 可利用现有商用硬件（P4/INT 交换机、RNIC、SmartNIC）落地**

- CC 算法：ACC、SIRD、OSCAR、CCC、Odin、CSIG、Barre、SwCC、PowerTCP、Pyrrha、Fork。
- 流控/PFC/可靠性：Orderlock、Revisiting RDMA Reliability for Lossy Fabrics、Hawkeye、FLB、InfiniFlow、FlexPass。
- 负载均衡：PLB、REPS、SGLB、Network Load Balancing with In-network Reordering、Halflife、Ethereal、Hopper。
- 代码可复用的优先项：ACC、REPS；其余多数需按论文自行实现或等待 artifact。

**③ 需要新硬件/新 Fabric，适合了解设计方向或做架构预研**

- 光交换/可重构：Jupiter Evolving、Lightwave Fabrics、MixNet、InfiniteHBD、ATOP→ZCube、Harvest、Opus、NegotiaToR、RotorNet、Reconfigurable Torus Fabrics。
- 在网计算/SmartNIC：NetRPC、ClickINC、SwitchVM、Horus、Direct Telemetry Access、RoCE BALBOA、FpgaNIC、TNIC、PeRF。
- 生产 Fabric：Alibaba HPN、Meta RoCE、Alibaba Stellar、Astral、Falcon、Connecting 100K+ GPUs、Pegasus、Matryoshka。
- 代码可复用的优先项：RoCE BALBOA（FPGA/SmartNIC artifact）；其余生产系统基本无公开代码。

### 6.4 读论文时的判断建议

- **“需不需要硬件支持”要分两层看**：
  - *算法/机制本身*：如 CC 算法、集合通信调度、作业调度，往往可以在普通服务器或仿真中验证；
  - *论文的完整实现/评测*：如 Halflife 需 Tofino、Barre/SwCC 需可编程 RNIC/SmartNIC、ACC 需 Tofino TCD 标记、光交换论文需 OCS，这类在表中标为 `是`。
- **“需不需要修改协议”不等于“能不能部署”**：很多 `部分`（ECN/INT/PFC/队列优先级/流表/ECMP）在现网中已经存在，只需配置或控制面配合；`是` 也不一定意味着标准化新协议，可能只是修改端主机传输逻辑或 NIC 行为。
- **开源核实有边界**：本表 `未见/未核实` 较多，主要受检索方式和 2026 最新论文影响；如果准备复现某篇论文，建议再查论文 PDF 的 Artifact/Data Availability 段落和作者主页。

---

## 七、按会议/年份的检索入口与主题索引

### 7.1 检索入口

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

### 7.2 按主题快速索引（关键词 → 代表论文）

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

> 备注：本文件为《AI 集群网络拥塞控制与流控：顶会论文调研》的单文件完整版，合并了研究脉络、Top 25 推荐、分类清单（含硬件/开源/协议标注）、开源核实与选型建议，并已对重复条目去重；2026 年会议按当前公开录用列表收录。标注为基于论文内容与公开信息的工程判断，具体部署前请以论文原文实现章节与 artifact 为准。
