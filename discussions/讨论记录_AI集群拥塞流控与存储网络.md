# 讨论记录：AI 集群拥塞与流控 / 存储网络

- 会话标题：AI集群拥塞与流控论文调研
- 会话 ID：`ses_d500d47a5ffe3j7eQmd3BX0WHi`（OpenCode）
- 导出时间：2026-12-27 21:50:12
- 说明：按时间顺序整理用户提问与助手最终回复；工具调用和过程性短消息已省略。助手回复中的标题已降级以便目录阅读；原始回复中引用的本地路径在仓库内对应 `docs/` 下文件。

---

## 用户（2026-12-26 09:24）

调研近几年网络、系统领域的顶会文章，主要关注AI集群下的拥塞和流控问题，我要所有的文章

---

## 助手（2026-12-26 09:33）

已完成调研，完整清单已写入：

**`/home/cc/AI集群拥塞与流控_顶会论文调研.md`**（约 520 行、400 余条论文条目）

#### 文件结构

1. **研究脉络速览** — 7 条主线（AI 流量特征、包喷洒 vs 流级 CC、无损/PFC 反思、领域专用传输、集合通信协同、生产 Fabric、光交换/可重构拓扑）
2. **必读推荐 Top 25** — 按主题挑读的入门顺序
3. **分类论文清单**（10 类，`★` 标记与 AI 集群拥塞/流控高度直接相关）：
   - 立场/愿景/流量特征与测量
   - 生产系统、AI Fabric 与网络架构
   - 拥塞控制算法（CC）
   - 流控、PFC、无损网络、缓冲与可靠性
   - 负载均衡、多路径与路由
   - 集合通信、通信调度与拥塞规避
   - 在网计算、SmartNIC 与可编程数据面
   - 遥测、诊断与可观测性
   - 光交换、可重构网络与拓扑
   - 作业调度、流量工程与拥塞感知
4. **补充** — SIGCOMM Workshop（NAIC/APNet）、IMC/INFOCOM/CoNEXT/期刊、强相关 arXiv 预印本
5. **按会议/年份的检索入口** + **按主题快速索引**

#### 覆盖范围

- 会议：SIGCOMM、NSDI、HotNets、SOSP、OSDI、EuroSys、ASPLOS、ATC、MLSys
- 年份：2022–2026（2026 按已公开录用列表收录）
- 每条包含：标题、会议+年份、简短中文说明

#### 说明

- 2026 年会议收录以当前公开 accepted list 为准，个别论文信息可能随会议推进更新。
- 由于“所有文章”的口径较宽，清单收录了与 AI 集群网络拥塞/流控**密切相关**的支撑工作（如集合通信调度、遥测、拓扑、生产集群经验），并在条目中用 `★` 区分直接相关度。
- 研讨会与 arXiv 补充单独列出，不与顶会主会混淆。

如需进一步整理，我可以把这份清单导出为 **CSV / BibTeX**，或补充每篇论文的作者与 PDF 链接列。

---

## 用户（2026-12-26 11:10）

分类进行整理，并指出需不需要硬件支持，有没有开源代码、需不需要修改协议

---

## 助手（2026-12-26 11:16）

已完成分类整理与工程属性标注，生成新文件：

**`/home/cc/AI集群拥塞与流控_分类标注版.md`**（319 篇去重论文，10 个主类 + 3 个补充类）

#### 标注方式

每篇论文一行，新增三列：

| 维度 | 取值 |
|---|---|
| **硬件支持** | `否` 纯软件 / `可选` 依赖或受益于现有商用硬件（RDMA NIC、P4/INT 交换机、SmartNIC、GPU 互连）/ `是` 强依赖定制或新硬件（可编程 RNIC、光交换、FPGA、定制 Fabric 等） |
| **开源代码** | `有（仓库链接）` / `未见` / `未核实` |
| **修改协议** | `否` 仅库/调度/仿真/分析 / `部分` 基于现有协议有限扩展或配置 / `是` 需改传输协议、CC、NIC/交换机数据面或路由流控机制 |

#### 总体分布（319 篇）

- **硬件**：`否` 99 篇（31%）、`可选` 94 篇（29%）、`是` 126 篇（40%）
- **开源**：已核实有代码 11 篇（3%）、未见 83 篇（26%）、未核实 218 篇（68%）、综述不适用 7 篇
- **改协议**：`否` 136 篇（43%）、`部分` 63 篇（20%）、`是` 120 篇（38%）

#### 各主题特点

- **最适合纯软件落地**：3.6 集合通信/调度（47 篇）与 3.10 调度/TE（21 篇）——多数硬件 `否`、协议 `否`；开源也相对最多。
- **几乎都要改协议**：3.3 拥塞控制（45 篇，36 篇 `是`）与 3.4 流控/PFC/无损（23 篇，16 篇 `是`）。
- **全部依赖特定硬件**：3.7 在网计算/SmartNIC（29 篇）、3.9 光交换/可重构（11 篇）全部 `是`。
- **生产 Fabric 类**（3.2，55 篇）：高度依赖定制硬件/拓扑，代码基本不公开。
- **诊断/遥测类**（3.8，15 篇）：多数依赖现有可观测性能力，不强制改协议。

#### 已核实的开源仓库（11 个 + 1 个数据集）

- **TACCL** — `github.com/microsoft/taccl`
- **ACC** — `github.com/WonderCharlie/ACC`
- **AutoCCL** — `github.com/gbxu/autoccl`
- **SyCCL** — `github.com/aliyun/syccl`
- **ForestColl** — `github.com/liangyuRain/ForestColl`
- **MSCCL++** — `github.com/microsoft/mscclpp`
- **FuseLink** — `github.com/axio-project/FuseLink`
- **RoCE BALBOA** — `github.com/fpgasystems/BALBOA_AE`
- **UCCL-Tran** — `github.com/uccl-project/uccl`
- **REPS** — `github.com/tommasobo/REPS_EuroSys_Artifact`
- **COMET** — `github.com/bytedance/flux`
- **Crux** — 仅数据集 `github.com/alibaba/alibaba-lingjun-dataset-2023`，系统代码未公开

#### 几点校正

- **Halflife**（EuroSys'24）：实际在 Tofino P4 交换机上实现 → 硬件 `是`、协议 `是`，未找到公开代码。
- **Hopper**（arXiv'25）：论文明确无需专用硬件或交换机改动 → 硬件 `否`、协议 `部分`。
- **ACC**（NSDI'24）：SoftRoCE 内核实现，实验需 Tofino TCD 标记 → 硬件 `是`，代码已开源。

#### 说明

`未核实` 占比较高，主要因为 2026 最新论文、部分 workshop 论文未逐一检索，以及 GitHub 搜索可能漏掉命名与论文缩写不一致的 artifact；文末 §5 已列出检索方式、已核实仓库和“有线索但未确认”的项目。如果准备复现某篇论文，建议再查论文 PDF 的 Artifact/Data Availability 段落。

---

## 用户（2026-12-26 11:16）

先整理到一个文档中

---

## 助手（2026-12-26 11:17）

已将全部内容合并为一份单文件完整版：

**`/home/cc/AI集群拥塞与流控_完整调研报告.md`**（659 行，319 篇去重论文）

#### 文档结构

1. **一、调研说明与标注口径** — 硬件支持、开源代码、修改协议三项属性的判定标准
2. **二、研究脉络速览** — 从传统 DCN 拥塞控制到 AI 集群专用机制的演进
3. **三、必读推荐 Top 25** — 按主题挑读
4. **四、分类论文清单（4.1–4.13）** — 每篇一行，含会议/年份、硬件支持、开源代码、改协议、中文说明
   - 4.1 立场、愿景、测量（29）
   - 4.2 生产系统、AI Fabric（55）
   - 4.3 拥塞控制算法（45）
   - 4.4 流控、PFC、无损（23）
   - 4.5 负载均衡、多路径、路由（12）
   - 4.6 集合通信与调度（47）
   - 4.7 在网计算、SmartNIC（29）
   - 4.8 遥测与诊断（15）
   - 4.9 光交换、可重构（11）
   - 4.10 作业调度、TE（21）
   - 4.11 Workshop（7）
   - 4.12 期刊/其他会议（11）
   - 4.13 arXiv/工业报告（14）
5. **五、开源代码核实结果** — 12 个已核实仓库/数据集 + 检索线索与局限
6. **六、统计与工程选型建议** — 总体分布、分类分布、按落地门槛分三档推荐
7. **七、检索入口与主题索引** — 各会议录用页链接 + 关键词索引

#### 已完成的整理

- 合并原调研清单与分类标注版，**消除跨类重复**：319 篇论文标题全部唯一
- 修复章节编号：分类清单统一为 4.x，文末检索入口为 7.x，正文交叉引用同步更新
- 统一格式：所有表格列数校验通过，无残留的旧编号引用
- 原文件 `AI集群拥塞与流控_顶会论文调研.md` 和中间版 `AI集群拥塞与流控_分类标注版.md` 保留未动，便于对照

后续如需导出 PDF/HTML、精简版（仅顶会主会）或按“硬件/开源/协议”筛选的专题清单，可以直接基于这份文件继续。

---

## 用户（2026-12-27 15:19）

场景是存储网络，主要是推理场景的kv缓存和训练场景的checkpoint的话，有什么推荐论文，或者其他和存储相关的AI集群网络论文也行‘

---

## 助手（2026-12-27 15:23）

我按“存储网络”视角筛选了一份推荐清单，并整理成独立文档：

**`/home/cc/AI集群存储网络_推荐论文.md`**（约 50 篇，含会议/年份、与网络/存储的关联、开源状态、选读路线）

#### 最值得优先读的 5 篇

| 论文 | 会议/年份 | 为什么值得读 |
|---|---|---|
| **Mooncake** | FAST 2025（Best Paper） | KV cache 存储网络的基准论文：以 KVCache 为中心的分离架构，Transfer Engine 用 RDMA 传输，Store 池化 CPU/DRAM/SSD/NIC，并在 Kimi 生产环境中验证 |
| **DualPath** | SIGCOMM 2026 | 直接解决存储网络瓶颈：prefill 侧存储 NIC 饱和、decode 侧存储 NIC 空闲；新增“storage→decode→RDMA→prefill”双路径 |
| **AITURBO** | FAST 2026 | 利用加速器间高带宽计算 Fabric 承载 AI 存储流量；覆盖 checkpoint 读写与 KV-cache 读；华为生产训练集群部署 |
| **Checkmate** | NSDI 2026 | 用硬件多播把梯度复制到 CPU shadow 集群，实现每轮 checkpoint 且几乎零训练开销；是把 checkpoint 与网络结合的代表性工作 |
| **3FS / FalconFS** | SC 2024 / NSDI 2026 | 分别代表 DeepSeek 与华为的 AI 高带宽分布式文件系统，是 checkpoint 和 KV cache 的远端存储底座 |

#### 按场景分类的推荐

**① 推理 KV Cache：存储/传输系统**
- **Mooncake**（FAST'25）：以 KVCache 为中心的分离架构
- **LMCache**（arXiv'25）：开源 KV cache 层，支持 CPU/SSD/远端对象存储多级 offload
- **DualPath**（SIGCOMM'26）：storage→decode→RDMA→prefill 双路径
- **SYMPHONY**（NSDI'26）：计算与 KV cache 存储解耦，提供 advisory prefetch
- **Aqua**（ASPLOS'25）：在 scale-up GPU 域内通过网络加速内存换页
- **TurboBus**（SIGCOMM'26）：通过 scale-up fabric 池化 PCIe 带宽，提升 KV-cache offload 推理
- **IMPRESS**（FAST'25）、**CachedAttention**（ATC'24）、**Bidaw**（FAST'26）：多级/前缀 KV 存储与 I/O 优化
- **SolidAttention**（FAST'26）：基于 SSD 的 KV cache 与投机预取

**② KV Cache：跨网络传输、压缩与路由**
- **KVServe**（SIGCOMM'26）：根据服务上下文自适应压缩 KV，降低跨网络和存储边界的字节数
- **KVCodec**（SIGCOMM'26）：用 GPU 原生视频编解码压缩远端 KV
- **ARK**（NAIC'26 Workshop）：分析 KV cache 传输中的 ECMP/哈希路由碰撞
- **Connex**（SIGCOMM'26）：worker 迁移期间保护在途 KV 传输，并用 credit-based backpressure 做反压
- **DroidSpeak**（NSDI'26）：跨微调模型变体共享 KV cache
- **CacheBlend**（EuroSys'25）、**CacheSlide**（FAST'26）：RAG/Agent 场景下的 KV 复用

**③ KV Cache：负载表征与 I/O 策略**
- **KVCache Cache in the Wild**（ATC'25）：大型云厂商的 KV cache 真实复用模式与缓存淘汰
- **An I/O Characterizing Study of Offloading LLM Models and KV Caches to NVMe SSD**（CHEOPS'25）：卸载到 NVMe SSD 的 I/O 特征
- **LLM KV-cache: To Restore or To Recompute**（HotStorage'26）：恢复与重算的权衡，以及 I/O-aware 策略

**④ 训练 Checkpoint：网络内/存储路径**
- **Checkmate**（NSDI'26）：在网络内用多播复制梯度
- **ByteCheckpoint**（NSDI'25）：统一的 checkpoint 系统，支持异步保存/加载和多种存储后端
- **FlowCheck**（EuroSys'25）：将 checkpoint 与训练解耦，异步写入存储
- **FastPersist**（arXiv'24）：NVMe 写路径优化
- **AdaCheck**（FAST'26）：利用冗余信息缩小 checkpoint
- **GEMINI**（SOSP'23）、**MoEvement**（NSDI'26）：使用内存或稀疏 checkpoint 进行快速恢复
- **Universal Checkpointing**（ATC'25）、**DataStates-LLM**（HPDC'24）、**LowDiff**（SC'25）、**PCcheck**（ASPLOS'25）：重分片加载、惰性异步、差分与并发持久化

**⑤ 存储集群与存储网络基础设施**
- **3FS**（SC'24/开源）、**FalconFS**（NSDI'26）、**AITURBO**（FAST'26）
- **Tectonic-Shift**（ATC'23）：面向大规模 ML 训练的复合存储 Fabric
- **OS2G**（ASPLOS'25）：DPU 卸载对象存储访问
- **Scalio**（OSDI'25）：DPU JBOF + RDMA/NVMe-oF target offload
- **CETOFS**（FAST'26）：disaggregated NVMe SSD / NVMe-over-RDMA 的用户态文件系统
- **GeminiFS**（FAST'25）：GPU 直接访问 NVMe 的文件系统
- **Presto**（SIGCOMM'26）：RMT TCP 栈，支持 NVMe-oF/SPDK

**⑥ 内存池化/CXL：下一层“存储网络”**
- **MemChannel**（NSDI'26）：switched CXL 内存池的传输与拥塞控制（强烈推荐，和拥塞控制最相关）
- **Octopus**（NSDI'26）：稀疏 CXL memory pod 拓扑
- **PD3**（NSDI'26）：DPU 辅助 disaggregated memory 预取
- **Tigon**（OSDI'25）、**DistVS**（NSDI'26）、**COARSE**（HPCA'22）、**CENT**（ASPLOS'25）

**⑦ 存储流量与训练/推理流量共网**
- **STORM**（SIGCOMM'26）：NIC 级 RDMA 请求调度，同时覆盖存储 fan-out 与 AI 训练集合通信
- **Hawkeye**（SIGCOMM'25）：PFC provenance 的 RDMA 异常诊断
- **Aegis**（SIGCOMM'26）：存储与延迟敏感 RPC 竞争下的放置与在线适配
- **MonkeyTree**（SIGCOMM'26）：通过 RDMA 内存 checkpoint/restore 迁移作业
- **Meta RoCE**（SIGCOMM'24）、**Alibaba HPN**（SIGCOMM'24）、**Alibaba Stellar**（SIGCOMM'25）：生产网络背景

#### 选读路线建议

- **想快速入门 KV cache 存储网络**：Mooncake → LMCache → DualPath → AITURBO → SYMPHONY → MemChannel → ARK
- **想快速入门 checkpoint 存储网络**：Checkmate → ByteCheckpoint → FlowCheck → 3FS/FalconFS → AITURBO → FastPersist/AdaCheck → STORM
- **想做存储集群网络架构**：3FS → FalconFS → AITURBO → Tectonic-Shift → OS2G/Scalio → CETOFS → Presto
- **想做共网拥塞与诊断**：Meta RoCE/HPN/Stellar → Hawkeye → STORM → Aegis → Checkmate/MonkeyTree

文档里还附了开源仓库汇总（Mooncake、LMCache、3FS、FalconFS、Checkmate、ByteCheckpoint、FlowCheck、AdaCheck、InfiniGen、FuseLink、Aegis 等均已核实）。如果你希望，我可以把这份存储网络专题作为新的一节（如 `4.14 存储网络专题`）合并进主报告 `AI集群拥塞与流控_完整调研报告.md`。

---

## 用户（2026-12-27 15:50）

最推荐的这五篇先给我解读一下

---

## 助手（2026-12-27 15:53）

先说明一下：推荐表第 5 行是 **3FS / FalconFS** 两个系统。下面以 **3FS** 为第 5 篇主讲，FalconFS 作为同一层的补充对比。五篇刚好串成一条链：

**存储底座（3FS/FalconFS）→ 存储层借用计算网（AITURBO）→ KV 全局池化（Mooncake）→ KV 双路径跨网（DualPath）→ Checkpoint 网络内复制（Checkmate）**

---

#### 1. Mooncake（FAST 2025，Best Paper）

**一句话**：把 KV Cache 当成“一等存储对象”，用全局分布式缓存池 + 以 KV 为中心的调度，把 LLM 服务从“算不动”变成“用存储换计算”。

**问题**
- Prefill 计算密集、Decode 内存/延迟敏感，混部会互相干扰。
- 多轮对话、长上下文、Agent 场景中前缀高度复用，但单机 HBM/DRAM 容量有限。
- 本地缓存容量不足：LLaMA3-70B 每 token 约 320 KB，1 TB DRAM 只能存约 300 万 token，远达不到理论命中率。

**核心设计**
- **PD 分离 + 全局 KV 池**：Prefill 和 Decode 分池，同时把 GPU 集群里闲置的 CPU、DRAM、SSD、RDMA NIC 组织成 `Mooncake Store`，做跨节点 KV 缓存池。
- **Conductor 全局调度**：对每个请求，综合“前缀命中长度 + 预填充队列时间 + KV 传输时间”估算 TTFT，选择 prefill/decode 实例；命中不够就重算，SLO 无法满足则直接拒绝。
- **热点副本与负载均衡**：热点 KV block 自动复制到多个 prefill 节点，避免单点取 KV 造成拥塞；冷 block 按 LRU 淘汰。
- **Transfer Engine**：多 RDMA NIC 聚合、拓扑感知路径选择、16 KB 切片、endpoint 池化、故障时切换路径；支持 DRAM↔DRAM、GPU↔GPU，使用 RoCEv2。
- **长上下文 Prefill**：用 chunked pipeline parallelism（CPP）把长请求分块流水，减少跨节点通信和对 KV 传输的干扰。

**关键结果**
- 有效请求容量提升 **59%–498%**；Kimi 生产集群 A800/H800 分别多处理 **115%/107%** 请求，日均 **1000 亿+ token**。
- 全局缓存相对本地缓存，命中率最高 **2.36×**，prefill 计算时间最多降低 **48%**。
- Transfer Engine 在 4×200 Gbps 和 8×400 Gbps 下达到 **87 GB/s / 190 GB/s**，约为 TCP 的 **2.4× / 4.6×**。
- 128k token 输入、95% 前缀命中时，prefill 时间降低 **92%**，TTFT 降低 **86%**。

**怎么读 / 局限**
- 它没有发明新的拥塞控制算法；拥塞主要靠“副本 + 多路径 + 调度 + 足够的 NIC 带宽”规避。论文明确建议单 A800 至少 **100 Gbps** 网络带宽，低于这个值性能明显恶化。
- Transfer Engine 是独立可复用的，Mooncake 论文提到它也被 Moonshot 的 checkpoint 传输服务使用。
- 局限：依赖高带宽 RDMA/RoCE 和较大的 DRAM/SSD 缓存池；Conductor 的全局元数据/调度扩展性、多租户隔离、细粒度拥塞控制都不是重点。

---

#### 2. DualPath（SIGCOMM 2026）

**一句话**：Agentic 推理里 KV Cache 加载是主瓶颈；DualPath 让 Decode 节点也帮忙读存储，再通过计算网 RDMA 转给 Prefill，把“Prefill 侧存储 NIC 饱和、Decode 侧存储 NIC 闲置”的不对称打平。

**问题**
- 多轮 Agent 轨迹：平均 157 轮、上下文 32.7k、每轮只 append 429 token，KV 命中率约 **98.7%**，性能由 KV 读取 I/O 而非计算决定。
- PD 分离架构下，KV 默认由 Prefill 节点从外部存储读取，Prefill 的 S-NIC 被打满，Decode 的 S-NIC 大量空闲。
- 从 Ampere 到 Blackwell，GPU 算力增长远快于 NIC 带宽和 HBM 容量，I/O-compute 比下降约 **14.4×**。

**核心设计**
- **双路径加载**：
  - 传统路径：storage → Prefill buffer → Prefill HBM。
  - 新路径：storage → Decode buffer → 通过计算网 RDMA → Prefill HBM；Decode 读到的 KV 按 layer 流式传给 Prefill，与计算重叠。
- **FullBlock / LayerBlock**：访问存储用 FullBlock（所有层），计算网传输和 HBM 加载用 LayerBlock（单层），适配 layer-wise prefill。
- **CNIC-centric 流量管理**：所有 GPU 的 H2D/D2H 都经过 GPU 配对的 compute NIC，这样可以用计算网的 QoS 统一隔离：模型推理集合通信用高优先级 VL，KV 传输用低优先级 VL，论文配置约 **99%** 带宽留给高优先级，剩余给 KV 防饿死；RoCE 下对应 TC/DSCP。
- **调度器**：PE/DE 分别做负载均衡；选择读取侧时看哪边磁盘读队列更短；PE 内部用 compute quota 控制 batch 内 attention 层执行时间，减少 GPU 气泡。
- **理论分析**：在 8 GPU/节点、S-NIC 50 GB/s、内存 500 GB/s 等假设下，推导出无瓶颈的 P/D 比例约为 **1/7 ~ 7/2**。

**关键结果**
- 离线推理吞吐最高 **1.87×**；在线服务平均 **1.96×**；APS 容量 DS27B **1.67×**、DS660B **2.25×**。
- 消融：仅 layer-wise prefill 降 JCT **17.21%**；加双路径降 **38.19%**；再加调度降 **45.62%**。
- 存储 NIC 负载 max/avg 从 **1.53** 降到 **1.18**；attention 执行时间 max/avg 低至 **1.06**。
- 最大规模 1,152 GPU（48P96D）近线性扩展；在线 44P88D 达到 8.8 APS。

**怎么读 / 局限**
- 这是“数据路径 + 网络 QoS”的创新，不是新的拥塞控制算法。它通过 P/D 比例设计和低优先级 VL 来“规避”计算网拥塞，论文假设计算网本身不拥塞。
- 对存储网络研究最有启发的一点：**存储带宽不是一个总池子，而是按 engine 不对称分布的**；可以把计算网的间歇空闲带宽当作存储 I/O 的第二路径。
- 局限：需要计算网有足够空闲带宽；依赖 IB VL 或 RoCE TC 做隔离；增加 host DRAM 缓冲和 H2D 开销；当前是按请求选一条路径，没有把同一个请求拆分到两条路径（作者列为 future work）；对存储网络和计算网联合拥塞控制的讨论还不够。

---

#### 3. AITURBO（FAST 2026）

**一句话**：云存储层直接“借用”加速器之间的高带宽计算 Fabric，并通过 grouped I/O API 在存储层透明地做去重、分阶段、负载均衡的读写计划。

**问题**
- AI 作业（checkpoint 写、checkpoint 读、KV Cache 读）是典型的大块、突发、可异步 I/O；在华为云，AI 作业已占本地数据中心 **10%+** 的存储带宽。
- 分离式存储有两个硬约束：
  - 后端存储带宽按需扩容很贵（1.6 GB/s 到 80 GB/s，单位 GB 成本约 **16×**）。
  - 前端每个节点只有少量 S-NIC，带宽远低于计算 Fabric。
- 应用层优化重复且脆弱：Megatron 为 checkpoint 写了约 **2,228 行**优化代码，效果还不一定最优。

**核心设计**
- **两个洞察**：
  1. AI 作业时 host DRAM 和 compute fabric 往往闲置，可拿来当高速 staging buffer；写 checkpoint 时用 DRAM 暂存，牺牲一点持久性换性能（两个 future：DRAM 写完 vs 后端持久化完成）。
  2. 存储层比应用更了解存储拓扑，只要应用告诉它“这是一个 group 的 I/O”，存储层就能全局规划。
- **Grouped I/O API**：`group_getfile` / `group_putfile` 这类接口，让一组 XPU 的读写作为整体提交。
- **Grouped Write**：
  - BLAKE3 checksum 做 chunk 级去重（4 MB 到整文件粒度），并缓存去重元数据。
  - 用双线性规划求最小传输时间的写计划，约束包括每节点出入带宽、链路带宽、DRAM buffer 容量；用 branch-and-bound 求解。
  - 写计划缓存复用、流水线执行；如果应用不需要持久化，可以只写 DRAM。
- **Grouped Read**：只从存储读一份重复数据，再通过 compute fabric 广播给其他节点（串行转发链对 bulk 传输接近最优）；还支持基于 group read 的分布式缓存。
- **系统组件**：job controller（无状态控制面）、staging buffer manager、communicator；用 P2P RDMA QP 替代 NCCL communicator，避免动态扩缩容时 communicator 初始化开销；tensor-native 文件类型避免序列化。
- **性能隔离**：把 AITURBO 的 QP 设为最低优先级，best-effort 使用 compute fabric；依赖硬件 QoS（Strict Priority / ETS）。

**关键结果**
- 训练 checkpoint 比华为云通用存储 SFSTURBO 快 **3.9–58.8×**；在重复写场景比 Gemini 最高快 **5.9×**。
- 去重降低 checkpoint 时间 **4.3%–47.2%**；写计划负载均衡最多再降 **76%**。
- 浪费的 XPU 时间比 SFSTURBO 最多少 **6%**。
- Qwen72B 在 64 XPU 上、checkpoint 已缓存时加载只需 **2.25 s**。
- Mooncake + AITURBO 在 KV Cache 读场景 TTFT 降低 **23%**。
- 接入成本低：Megatron 只增加 **286 行**代码，对比原有 2,228 行应用层优化。

**怎么读 / 局限**
- 核心不是“更快的 SSD”，而是**把 compute fabric 当作存储系统的第二数据面**，并用 grouped API 让存储层做全局流量工程。它做的是“计划型负载均衡 + 去重”，不是反应式拥塞控制。
- 局限：只适合大块传输，小 I/O 收益有限；QoS 只用了硬件最低优先级，同 XPU 上作业共置的复杂隔离留作未来工作；DRAM-only checkpoint 的持久性/损坏文件处理是额外代价；写计划依赖去重模式和拓扑假设；评测规模到 64 XPU，生产主要覆盖训练，推理还在扩展中。

---

#### 4. Checkmate（NSDI 2026）

**一句话**：Checkpoint 不一定非要 GPU 拷贝、再写存储；数据并行训练里梯度本来就在网络上，用可编程交换机多播一份给 CPU shadow 集群，让 CPU 重放 optimizer step，就能做到“每轮 checkpoint 且训练不停顿”。

**问题**
- 传统 checkpoint 是 copy-persist：GPU → CPU/DRAM → 存储，带来 GPU 停顿；异步、分片、Gemini 等只能缓解，无法消除。
- LLaMA3-405B 在 16K GPU 上训练，30 分钟一次 checkpoint，单次故障平均重复 **4,096 GPU-hours**；Meta 报告 419 次故障，浪费算力可达 **170 万 GPU-hours**。即使最优频率（每 32 轮）也仍浪费 **30 万+ GPU-hours**，约 **330 万美元**。

**核心设计**
- **两个洞察**：
  1. 模型更新是确定性的：旧模型状态 + 梯度 + optimizer step = 新状态。
  2. DP 训练中梯度每轮本来就在网络上 AllReduce。
- **网络内多播**：
  - 训练节点给最终归约梯度打 1-bit tag；用 heartbeat 式 tagging 把 tag 分散到 AllGather 的多个 round，保证每个梯度块恰好被标记一次，避免 n 路 incast。
  - ToR 可编程交换机识别 tag，把梯度多播给训练对端 + 对应 shadow 节点；普通流量按 L2 正常转发。
  - 交换机重写 TCP option 里的 sequence number，让 shadow 节点把镜像流看成连续 TCP 流；shadow 按 NCCL 的确定性顺序重组 bucket、映射到模型层。
- **Shadow 集群**：CPU 节点只跑 optimizer step，不做 forward/backward；optimizer 可跨多个 shadow 节点分片；shadow 节点配双 NIC，避免两个边界 rank 同时发送造成瓶颈。
- **可靠性与隔离**：给 shadow 连接启用 PFC，保证 tagged 梯度不丢；shadow 走专用交换机端口/额外端口，和训练流量隔离；多播只在 ToR 复制，额外网络资源在 16K GPU、128 DP group 下约 **256 条多播流、<0.8%**。
- **恢复**：shadow 节点保存模型参数和 optimizer 状态；超时后 consolidate 成完整 checkpoint，再提供给训练节点恢复。

**关键结果**
- 每轮 checkpoint 时训练吞吐与“无 checkpoint”基线持平。
- 相比 CheckFreq：checkpoint 频率高 **5–34.5×**，每次故障重复工作少 **80%–97.1%**；相同频率下吞吐高 **1.3–6.5×**。
- 相比 Gemini 的每轮 checkpoint：平均吞吐高 **1.32–2.7×**。
- 小模型 checkpoint 时间可低至 **25 ms**（ResNet50）；GPT2-1.5B、GPT3-XL 在 **600 ms** 内完成。
- 论文模拟：16K GPU、54 天、0.5% 故障率下节省 **7 万 GPU-hours**；405B 场景 shadow 消耗约 **16.6 万 CPU-node-hours**，把浪费 GPU 时间从 30 万+ 小时降到 **4,367 小时**，节省约 **260 万美元**。

**怎么读 / 局限**
- 这是“网络即 checkpoint fabric”的代表作：把 checkpoint 从“存储写事件”变成“网络多播 + CPU 重放”。对存储网络而言，它**直接消除了每轮 checkpoint 的存储写突发**，只在 consolidate 时产生较少的大块持久化写入。
- 但它不是“零成本”：需要可编程交换机、额外 shadow CPU 集群、额外交换机端口和 PFC 配置；shadow 内存不是持久存储，最终仍需落盘；依赖 DP 梯度语义和确定性 optimizer；论文是 16 节点原型 + 大规模模拟，真实 16K 规模下的交换机状态、PFC 背压、shadow 故障域、多租户隔离还需要验证。
- 从拥塞控制角度看，它用 **PFC + 专用端口 + 多播** 做无损隔离，而不是端到端 CC；PFC 的 head-of-line/背压扩散和死锁风险是工程上需要重点关注的点。

---

#### 5. 3FS（DeepSeek，SC'24 Fire-Flyer AI-HPC 论文 + 2026 部署系统论文）

**一句话**：为 AI 基础设施从头设计的超带宽分布式文件系统，用 FUSE 兼容性 + 共享内存零拷贝数据面 + FoundationDB 元数据 + RDMA/SSD + BIBD 布局 + EC，把 checkpoint 和 100 PiB 级 KV Cache 的吞吐与成本同时压下来。

> 第 5 行里的 FalconFS 是同一层的补充：3FS 强在**数据面带宽**（checkpoint / KV 大块读写），FalconFS 强在**元数据面和小文件随机遍历**。下面先讲 3FS，最后补 FalconFS。

**问题**
- 三个典型负载：
  1. 数据预处理：PiB 级中间结果反复读写。
  2. 模型 checkpoint：DeepSeek-V4-Pro 单次约 **10 TiB**，每 **5–20 分钟**写一次；同时可能有几十个训练/评测任务并发读 checkpoint。
  3. KV Cache：上下文最长到 1M token；chatbot 的 KV block 复用间隔 P99 **>12 小时**，需要 **100 PiB** 级 SSD 容量才能把命中率维持在 95% 以上。
- 必须同时满足：高带宽、一致性、异构 x86/ARM 兼容。

**核心设计**
- **数据解耦的 FUSE 客户端**：
  - 元数据和 POSIX 操作走 FUSE，保证兼容性。
  - 性能关键的数据 I/O 走共享内存 `Iov`/`Ior` 接口，绕过 FUSE kernel 和额外拷贝；用 FUSE 的 `FUSE_RELEASEDIR` 信号回收应用崩溃后的共享内存资源。
- **元数据**：
  - FoundationDB 提供 SSI 事务；元数据服务无状态，便于扩缩容。
  - 针对 AI 负载优化：只读 open 不持久化 fd；文件 size/mtime 更新在客户端聚合、每 5 秒批量上报；同一 inode 的更新用 rendezvous hashing 路由到固定元数据服务，减少事务冲突。
- **数据布局**：
  - 文件切成固定 chunk（默认 512 KiB，范围 64 KiB–64 MiB），分布到 chunk server。
  - **BIBD（Balanced Incomplete Block Design）chain table**：每个节点出现在相同数量的 chain 中，每对节点共同出现在相同数量的 chain 中；节点故障后流量能均匀迁移，且客户端可本地计算 chunk 位置，不用每次查元数据。
  - **CRAQ 式链复制**：写从 head 沿链传播，到 tail 提交；读可以从任意副本读已提交版本，聚合所有副本读带宽。
  - **best-effort EC**：满 chunk 且一段时间未改写后，从复制转为 EC（如 8+2、4+2）；部分更新先转回复制，避免分布式事务。
- **网络与流控**（论文第 7 节 “Congestion control at scale”）：
  - 数据读：chunk server 用 **RDMA WRITE** 写回客户端，server 侧 buffer 在 RDMA 完成后即可回收。
  - 数据写：chunk server 用 **RDMA READ** 从客户端拉数据，便于 server 控制并发。
  - **接收端授权（grant）**：多个 chunk server 同时 RDMA WRITE 到同一个客户端会造成 incast；客户端限制每个时刻最多 **32 个 in-flight 接收请求**，chunk server 先申请 grant 再写。
  - 写方向通过限制每个 chunk server 的 in-flight RDMA read 数量控拥塞；论文也指出这对 batched I/O 友好，但对 pipeline I/O 不友好。
  - EC 降级读、后台恢复、客户端概率性触发恢复，避免恢复流量冲击前台。
- **KV Cache 存储**：
  - KV block 按前缀 hash 索引，128 token 一块（约 112 KiB），复用 chunk server 的 RocksDB 做索引；淘汰用 LRU + `fallocate(PUNCH_HOLE)`；EC 配置 10+2 / 4+2；不做显式 TTL，满盘 LRU 淘汰。

**关键结果**
- 部署规模：约 **1 EiB** 总数据，其中 **100 PiB** KV Cache；KV 实例 300 个存储节点，通用实例 240 个节点。
- KV 读带宽平均 **6.3 TiB/s**、峰值 **10.8 TiB/s**；写平均 **530 GiB/s**、峰值 **858 GiB/s**；每个请求读齐 KV 的中位延迟 **14.7 ms**。
- KV 命中率 **94.1%–96.2%**（日级），周级平均约 95%–97.6%；观测 TTL 至少 **2.7 天**（API）/ **7.7 天**（chatbot）。
- GraySort 110.5 TiB 数据 **30 分 14 秒**，3.66 TiB/min。

**怎么读 / 局限**
- 这是“让存储网络真正跑满”的系统论文：RDMA、CRAQ、BIBD、EC、接收端 grant 流控、KV block 索引，每一条都和存储网络直接相关。
- 对拥塞控制研究最有价值的是：**存储网络的拥塞往往表现为接收端 incast、EC 恢复流量、元数据事务和副本链的尾延迟**，不是单纯的交换机队列问题；3FS 用应用层 credit/授权和布局算法解决，而不是改 DCQCN/PFC。
- 局限：32 个 in-flight 是固定阈值，比较粗；EC 部分更新要退回复制；元数据仍依赖 FoundationDB；没有显式 KV TTL；跨租户 QoS 和更细粒度的网络遥测/自适应流控还有空间。

**FalconFS（NSDI 2026）补充**
- 华为自动驾驶 DL 流水线的分布式文件系统，生产 **10,000 NPU 运行一年**。
- 问题：DL 训练是“小文件 + 超大目录树 + 随机遍历 + 突发访问 + 客户端内存紧张”；传统有状态客户端缓存元数据，缓存不够就请求放大，缓存够又吃掉大量客户端内存（10 亿目录缓存 10% 就要每节点 80 GiB）。
- 设计：**无状态客户端**，路径解析全部放服务端；**混合元数据索引**（常见情况按文件名哈希，热点文件名/哈希不均用 exception table 做 path-walk 或 overriding 重定向）；**惰性命名空间复制**（所有 MNode 持有目录树，inode 分片）；并发请求合并；VFS shortcut 兼容 Linux。
- 结果：相对 CephFS/Lustre，小文件读写吞吐最高 **5.72×**，DL 训练吞吐最高 **12.81×**（论文摘要口径）。
- 和 3FS 的分工：3FS 是“大块数据面带宽 + checkpoint/KV”，FalconFS 是“元数据面 + 小文件/随机遍历”。如果你的 checkpoint 目录元数据、数据集加载是瓶颈，FalconFS 更相关；如果是 checkpoint 写入和 KV 读取带宽是瓶颈，3FS 更相关。

---

#### 五篇放在一起看

| 论文 | 解决的核心瓶颈 | 关键手段 | 对存储网络/流控的启示 |
|---|---|---|---|
| **Mooncake** | KV Cache 容量与跨节点传输 | 全局 KV 池、Conductor 调度、Transfer Engine 多 NIC RDMA | 把 KV 当可调度存储对象；用副本和调度规避热点，而非新 CC |
| **DualPath** | Prefill 侧存储 NIC 饱和、Decode 侧闲置 | storage→decode→compute fabric RDMA→prefill 双路径 + VL 隔离 | 存储带宽按 engine 不对称；计算网可作第二存储路径，但需要 QoS/隔离 |
| **AITURBO** | 分离式存储带宽贵、应用层优化重复 | compute fabric staging + grouped I/O + 去重 + 规划型负载均衡 | 存储层做全局流量工程；计划型调度可替代部分反应式 CC |
| **Checkmate** | Checkpoint 每轮拷贝/写存储造成训练停顿 | 梯度网络内多播 + CPU shadow 重放 optimizer + PFC/专用端口 | 把 checkpoint 从存储写事件变成网络复制事件；无损隔离靠 PFC |
| **3FS** | 超大规模 checkpoint/KV 的带宽、一致性、成本 | FUSE 数据解耦、FoundationDB、CRAQ、BIBD、EC、接收端 grant | 存储网络拥塞常是 incast/恢复/元数据问题；应用层 credit 很有效 |

**三点总结**：
1. 这五篇里没有一篇提出“新的通用拥塞控制算法”；它们解决拥塞的方式是 **削峰（去重/压缩/缓存）、绕路（compute fabric 双路径）、隔离（VL/PFC/QoS）、授权（3FS grant）、放置（副本/BIBD/EC）**。这恰恰说明存储网络的 CC 研究还有很大空间：跨存储/计算 fabric 的端到端 CC、SLO 感知的 KV 流调度、PFC 与上层 credit 的协同、EC 恢复流量与前台 I/O 的隔离，都是可做的题。
2. **KV Cache 和 checkpoint 的流量性格完全不同**：KV 是随机块读、长尾复用、TTFT 敏感、重缓存和预取；checkpoint 是大块顺序写、突发、可去重/压缩/EC、可异步甚至可搬到 shadow 内存。读论文时要带着这个区别看，不要把它们当成同一种“存储流量”。
3. 如果按“存储网络”选题，建议的精读顺序是：**3FS（先理解生产存储底座和 incast/grant）→ Mooncake（KV 池化与 Transfer Engine）→ DualPath（跨 fabric 双路径与隔离）→ AITURBO（存储层 grouped I/O 与规划）→ Checkmate（网络内 checkpoint）**。前两篇偏“存储系统”，后三篇偏“网络/系统协同”，正好覆盖从底座到网络创新的完整谱系。

如果你愿意，我可以把这份解读整理成一份带原文链接和开源仓库的 Markdown 笔记，或者继续把其中某一篇（比如 DualPath 或 3FS 的流控部分）展开到“逐节精读”的程度。

---

## 用户（2026-12-27 15:59）

先整理，然后重点看看dualpath和3fs

---

## 助手（2026-12-27 16:01）

已把五篇解读整理成一份笔记：

**`/home/cc/AI存储网络_五篇推荐解读与精读.md`**

内容结构：五篇总览 → 逐篇速读 → **DualPath 精读** → **3FS 精读** → 选题启示 → 链接/开源汇总。下面把 DualPath 和 3FS 的重点展开。

---

#### 一、DualPath（SIGCOMM 2026）

> 精读所据正文是 arXiv:2602.21548，标题为 *DualPath: Breaking the Storage Bandwidth Bottleneck in Agentic LLM Inference*；SIGCOMM program 里的标题是 *Accelerating Agentic LLM Inference by Harvesting Disaggregated KV-Cache Storage I/O*。

##### 1. 它抓到的真问题：存储带宽按 engine 类型“偏科”

论文先量化了 agentic 负载：

- 平均 **157 轮**交互，平均上下文 **32.7k token**，每轮只新增 **429 token** → KV 命中率 **98.7%**；
- DeepSeek-V3.2 的 cache-compute ratio 约 **22 GB/PFLOP**；
- Ampere → Blackwell，GPU FLOPS 增长远快于 NIC 和 HBM，I/O-compute ratio 下降约 **14.4×**。

所以每轮 Prefill 的计算量很小，但要把整个 32.7k 上下文的 KV 从外部存储读进来。更关键的是架构不对称：

- 每 GPU 有独立的 **400 Gbps CNIC（计算网）**，每节点另有 **400 Gbps SNIC（存储网）**，两张网物理隔离；
- PD 分离下，命中 token 的 KV 默认只由 **Prefill Engine（PE）** 从存储读，PE 的 S-NIC 被打满；
- **Decode Engine（DE）的 S-NIC 基本空闲**；
- 计算网总带宽远大于存储网，但集合通信是亚毫秒突发，存在间歇空闲。

一句话：**存储带宽不是一个全局池，而是按 engine 不对称分布的**。这是全文最值得记住的观察。

##### 2. 核心设计：给 KV 读取加一条“计算网旁路”

两条路径：

- 传统：`storage → PE host DRAM → PE HBM`
- DualPath：`storage → DE host DRAM → RDMA over compute network → PE HBM`

配套四个关键机制：

1. **FullBlock / LayerBlock 两种布局**
   - 与存储交互一律用 **FullBlock**（所有层）；
   - PE→HBM、PE→DE、DE→PE 的传输用 **LayerBlock**（单层），匹配 layer-wise prefill 的逐层执行，和计算重叠。

2. **CNIC-centric 的 H2D/D2H**
   - 不用 GPUDirect / CUDA copy engine 直接走 PCIe，而是把所有 GPU 的 H2D/D2H 都经过 GPU 配对的 CNIC；
   - 加载：存储 → host DRAM → 向 CNIC 提交 RDMA Write 完成本地 H2D；
   - 这样 **CNIC 成为 GPU PCIe 流量的中心 QoS 调度点**，可以用计算网的 QoS 统一隔离 KV 流量和模型集合通信。

3. **流量隔离：VL/TC + WRR**
   - InfiniBand：推理通信走高优先级 VL，KV 传输走低优先级 VL；WRR 约 **99%** 带宽留给高优先级，**1%** 留给 KV 防饿死；
   - 附录 A.1 给了具体配置（`qos_high_limit=240`，`qos_vlarb_low` 中第 2 个 VL 权重 64，其余 192）；
   - RoCE 下对应 DSCP → TC、4 个无损 TC + PFC，用比例权重隔离。

4. **两级调度**
   - **Inter-Engine**：各 engine 上报读队列长度和 token 负载，请求优先分给读队列短的一侧；选路径时比较 PE 和 DE 谁的磁盘读队列更短；
   - **Intra-Engine**：只对 PE 做；用 **compute quota** 限制一个 forward batch 内 attention 层的预估执行时间，避免数据并行下各 GPU attention 时间不均造成 FFN 前的同步气泡；必要时对新增 token 做二分和 chunked prefill。

##### 3. 理论分析：什么时候双路径不会引入新瓶颈

在 8 GPU/节点、单机存储带宽 50 GB/s、内存带宽 500 GB/s、**计算网无拥塞**、调度均衡的假设下，推导 PE/DE 的 CNIC、DRAM 压力约束，得到无瓶颈区间：

**1/7 ≤ P/D ≤ 7/2**

这个结论说明双路径在多数实际 P/D 比例下是容量可行的；但也暴露了前提——**它假设计算网本身不拥塞**。DualPath 的拥塞管理本质是“避免制造拥塞 + QoS 隔离 + 容量规划”，不是处理已经发生的计算网拥塞。

##### 4. 关键实验数字

- 测试床：8× Hopper GPU/节点，**8×400 Gbps IB 计算 NIC** + **1×存储 NIC 接 3FS**，计算/存储网物理隔离；3FS 无 DRAM cache，可打满 400 Gbps 存储 NIC；
- 离线吞吐最高 **1.87×**，在线平均 **1.96×**；
- APS 容量：DS27B **1.67×**，DS660B **2.25×**；
- 消融（相对 Basic 的 JCT 降低）：仅 layer-wise prefill **−17.21%** → 加双路径 **−38.19%** → 再加调度 **−45.62%**；
- 存储 NIC 负载 max/avg 从 **1.53** 降到 **1.18**；attention 执行时间 max/avg 低至 **1.06**；
- 大规模：48P96D（1,152 GPU）离线 JCT 3,167 s vs 2P4D 的 3,201 s，近线性；在线 44P88D 达到 **8.8 APS**（2P4D 0.4 APS 的 22×）；
- 实现约 **5K 行**修改。

##### 5. 局限与可做的题

- **单请求不拆分**：一个请求当前只选一条路径；作者把“同一请求拆到两条路径”列为 future work——这正好是跨 fabric 联合调度和拥塞控制的好题目。
- **依赖硬件 QoS**：IB VL / RoCE TC + PFC 要全网一致配置；PFC 的 head-of-line、背压扩散、死锁风险没展开。
- **额外开销**：DE host DRAM 缓冲、CNIC H2D/D2H、layer 级细粒度传输。
- **P/D 比例需调参**：论文自己说大规模实验相比“多个小规模单元”没有额外 JCT/容量收益，主要价值是减少碎片化和调度灵活性。
- **工作集扩张**：第 8.2 节指出真实 agent 工具调用间隔会拉长 JCT，KV 工作集按 A² 扩张、存储成本按 A³ 增长；当前实验假设零工具调用延迟，真实命中率可能更低。
- **对存储系统的反向影响**：DualPath 把读请求来源从 PE 扩到 DE，存储集群要面对更多、更分散的客户端——这会直接影响 3FS 这类存储系统的 grant / 并发控制策略。

---

#### 二、3FS（Deployed System 论文，2026）

> 提醒：SC'24 对应的是 **Fire-Flyer AI-HPC**；这篇 “Deployed System: 3FS…” 的正式 venue 我尚未在 FAST'26/NSDI'26/ATC'25/OSDI'25 program 中核实到，引用时注意区分。

##### 1. 三个生产负载决定了它的设计

1. **数据预处理**：32 万亿 token 训练数据、数千亿 HTML，PiB 级中间结果反复读写；
2. **Checkpoint**：DeepSeek-V4-Pro 单次约 **10 TiB**，每 **5–20 分钟**写一次；几十路并发 checkpoint 读；
3. **KV Cache**：上下文最长 1M token；chatbot KV block 复用间隔 P99 **>12 小时**；需要 **100 PiB** 级 SSD 才能维持 95%+ 命中率。

三个目标：**高带宽、一致性、兼容性**（x86/ARM、多内核版本）。

##### 2. 数据路径：FUSE 管兼容，USRBIO 管带宽

- FUSE 峰值只有约 **400K IOPS**，4 KiB 读约 **1.6 GiB/s**，远低于 200 Gbps RNIC；还有应用↔内核↔daemon 的额外拷贝。
- 3FS 做**数据解耦的 FUSE 客户端**：
  - 元数据、普通数据、资源回收走 FUSE，保 POSIX 兼容；
  - 性能关键 I/O 走共享内存 `Iov`（注册给 RDMA NIC 的 buffer）和 `Ior`（提交/完成队列），`io_uring` 风格，绕过 FUSE 内核路径和一次拷贝；
  - 用 `<mountpoint>/3fs-virt/iovs` 目录 fd 做进程级 lease；应用崩溃时 FUSE 发 `FUSE_RELEASEDIR`，daemon 回收资源。

**读路径**：客户端发 RDMA RPC → chunk server Direct I/O 读本地 SSD → **RDMA WRITE** 回客户端。
**写路径**：chunk server 发 **RDMA READ** 从客户端拉数据 → CoW 写本地 SSD → 沿复制链传播。

##### 3. 元数据、布局、复制、EC

- **元数据**：无状态元数据服务 + FoundationDB（SSI 事务）。优化：
  - 只读 open 不持久化 fd；
  - size/mtime 客户端本地聚合、默认每 **5 秒**批量上报；精确值在 fsync/close 时向 chunk server 查询重建；
  - 同一 inode 的更新用 rendezvous hashing 路由到固定元数据服务，减少事务冲突。
- **BIBD 放置**：每个节点出现在相同数量 chain 中、每对节点共同出现在相同数量 chain 中；正常和单节点故障后流量都均匀；chain table 离线预计算，客户端本地算 chunk 位置，不查元数据。
- **CRAQ 读任意副本**：写沿链到 tail 提交；读可走任意副本，聚合所有副本读带宽；3FS 简化成每 chunk 最多一个 pending 版本 + CoW 保留已提交版本，省掉 WAL；读遇到 pending 时不问 tail，而是让客户端稍后重试。
- **Best-effort EC**：满 chunk 且一段时间未改写才从复制转 EC（如 8+2 / 4+2；KV 用 10+2 / 4+2）；部分更新先转回复制，避免分布式事务；EC 读时客户端并行读 k+1 块取最先到的 k 块。
- **恢复**：链内串行、跨链并行；EC 恢复由 chunk server 驱动，客户端降级读触发重建且 IOPS 限速。

##### 4. 流控：3FS 最值得看的部分

3FS 没有用 DCQCN/PFC 做端到端 CC，而是**应用层 receiver-driven credit + 布局 + 恢复策略**：

1. **读方向：RDMA WRITE + 客户端 grant**
   - chunk server 发起 RDMA WRITE，server buffer 完成后即可回收，不用等可能挂掉的客户端；
   - 多个 chunk server 同时写同一客户端会 **client-side incast**；
   - 客户端要求先拿 **grant**，限制每客户端并发 **in-flight receive 请求 = 32**；
   - 论文承认增加端到端延迟，但对维持集群可持续高带宽是必要的。
2. **写方向：RDMA READ + 每 chunk server in-flight 限制**
   - server 主动拉，便于 server 控制并发。
3. **Batched I/O vs Pipeline I/O**
   - 3FS 优化 batched I/O：对同一 chunk server 的多个读聚成一个 RPC，只占一个 slot，所以 32 阈值对 batched 友好；
   - pipeline I/O 每请求独立 RPC、各占一个 slot，对这个固定阈值不友好。
4. **布局与恢复即流控**
   - BIBD 避免故障后热点；链内串行恢复限制恢复流量；EC 恢复 / 客户端降级读限速；
   - **KV 特殊策略**：不做主动 EC 恢复，客户端只在降级读时概率性恢复——减少恢复写对前台的干扰；KV 丢了不影响正确性，热 KV 会被反复读自然恢复，冷 KV 可以保持降级直到淘汰。

##### 5. KV Cache 的组织

- KV 分 **CSA/HCA**（每 4/128 token 压成一个 KV 向量）和 **SWA**（最近 128 token）；
- 各层 CSA/HCA 按 128 token 组成一个 block：V4-Flash 约 **440 KiB**，V4-Pro 约 **630 KiB**；SWA + 未压缩 CSA tail block：V4-Flash 约 **5.64 MiB**，V4-Pro 约 **8.59 MiB**；
- 每个 KV block 作为 3FS 一个 chunk，key = 前缀 hash + KV 类型；复用 chunk server 的 RocksDB 索引，value 加 2 字节类型前缀与普通文件 chunk 区分，共用 bitmap allocator 和 batched RPC；
- 淘汰：LRU，删 RocksDB entry + `fallocate(FALLOC_FL_PUNCH_HOLE)` 打洞；**不显式执行 TTL**；
- 容错：V4 10+2 EC，V4.1-Flash 4+2 EC。

##### 6. 生产数字

- 全集群 18 个实例，约 **1 EiB** 数据；KV 专用实例 **300 个存储节点**、约 **100 PiB**；
- 通用实例 240 节点：每节点 1×96-core EPYC 9A85、12×96 GB DDR5、20×30.72 TB PCIe 5.0 SSD、2×CX-7 400 Gbps，RoCE；两副本约 64 PiB；
- KV 读平均 **6.3 TiB/s**、峰值 **10.8 TiB/s**；写平均 **530 GiB/s**、峰值 **858 GiB/s**；
- 每请求读齐 KV 中位延迟 **14.7 ms**；
- 日级命中率 V4-Flash 最低 **94.1%**、V4-Pro 最低 **96.2%**；周级平均约 95.0% / 97.6%；
- 观测 TTL 下界：API 至少 **2.7 天**，chatbot 至少 **7.7 天**；
- GraySort：110.5 TiB 数据 **30 分 14 秒**，**3.66 TiB/min**；峰值读 1105.3 GiB/s、写 230.05 GiB/s。

##### 7. 局限与可做的题

- **固定 32 in-flight**：粗粒度、静态，不区分 chunk 大小、RTT、租户优先级、读写混合；pipeline I/O 下会成瓶颈 → **自适应 grant/credit、按大小和 SLO 加权、与 DCQCN/PFC 协同** 是直接可做的题。
- **无端到端网络 CC**：grant 只能控接收端 incast，解决不了存储网交换机本身的公平性和拥塞。
- **EC 部分更新**：要转回复制，写放大和状态转换开销；best-effort 转换可能长期停在复制状态。
- **元数据**：全局 FoundationDB 的事务冲突和扩展性；论文自己把 per-user subtree 分区列为 future work。
- **KV 无 TTL**：完全 LRU，不区分模型/租户的缓存价值、SLO、成本。
- **多租户 QoS 缺失**：靠多实例拆分（KV 专用、通用、HDD）缓解；没有按租户/作业的带宽配额和优先级。
- **论文是生产观测型**：没有与 CephFS/Lustre 的同条件对比，复现依赖开源代码和真实负载。

---

#### 三、两篇放在一起看

DualPath 的实验床里，存储后端**就是 3FS**，且“3FS 无内部 DRAM cache、能打满 400 Gbps 存储 NIC”。所以两篇其实是同一条链路的两端：

- **3FS 关心**：存储集群如何用 grant、BIBD、CRAQ、EC、恢复限速，把 100 PiB 级 KV 稳定地喂给大量客户端；
- **DualPath 关心**：这些客户端（PE / DE）的 S-NIC 带宽不对称，如何把 DE 的空闲存储带宽和计算网的空闲带宽也用起来。

一个很自然的后续研究点是：**DualPath 把读来源从 PE 扩到 DE 后，3FS 的接收端 grant 和 incast 控制是否还成立？** 3FS 的 32 in-flight 是按“客户端”计数的；DualPath 让 DE 也变成 KV 读客户端，且 DE 还要把数据经计算网转给 PE，相当于把存储侧的接收端 incast 和计算网的低优先级流量耦合在一起。这里可以做跨存储网/计算网的联合 credit 与优先级调度——目前两篇都只处理了自己那一半。

---

## 用户（2026-12-27 21:48）

把当前的讨论和文档推送到远端的cc调研讨论

---
