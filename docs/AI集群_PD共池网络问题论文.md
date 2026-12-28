# AI 集群 PD 共池（非分离）网络问题论文

> 整理日期：2026-12-28  
> 主题：**PD 共池（Prefill/Decode 混部、非分离）** 视角下的网络、GPU fabric、KV/前缀移动、池内路由与弹性扩缩问题。  
> 配套文档：  
> - [`AI集群拥塞与流控_完整调研报告.md`](AI集群拥塞与流控_完整调研报告.md)（319 篇主报告）  
> - [`AI集群存储网络_推荐论文.md`](AI集群存储网络_推荐论文.md)（KV Cache / Checkpoint 存储网络）  
> - [`AI存储网络_五篇推荐解读与精读.md`](AI存储网络_五篇推荐解读与精读.md)（Mooncake / DualPath / AITURBO / Checkmate / 3FS）  
>
> **重要边界**：本文不是 PD 分离论文清单。Mooncake、DualPath、DistServe、Splitwise、KVServe、ARK 等“专用 P 池 + 专用 D 池 + 必跨池 KV 传输”的工作，只放在第 6 节做**边界对照**，不计入核心 14 篇。  
> **收录规模**：核心 14 篇、相邻/支撑 7 篇、边界对照 6 篇，另有 6 条预印本/补充注记。  
> **开源状态**：截至 2026-12-28 依据论文正文、项目页与 GitHub 仓库核实；“未见/未核实”表示未找到或未能独立确认，不代表绝对不存在。  
> **属性口径**：硬件支持（否/可选/是）、开源代码（有/未见/未核实）、修改协议（否/部分/是）。

---

## 0. 一页结论

### 0.1 先给结论

1. **PD 共池的核心网络问题，不是“把 KV 从 Prefill 池送到 Decode 池”。** 真正的痛点是：Prefill 与 Decode 共享同一批 GPU、HBM、PCIe、NVLink、RNIC、host DRAM 时，计算与通信互相争用；Prefill 突发会直接拉高 Decode 的 TPOT 尾延迟；统一池内又必须做 KV/前缀迁移、请求切分、路由和弹性扩缩。
2. **共池的第一原则是“能少搬就少搬”。** EcoServe 用实例内时间维分离和跨实例滚动激活，避免显式 KV 传输；Bullet 用同卡空间-时间共享，连 KV 迁移都不需要；Sarathi-Serve 用 chunked prefill 削平同实例 P/D 干扰。它们不是网络协议论文，但定义了“网络问题为什么会产生”。
3. **当池内必须搬 KV 时，问题从“带宽”升级为“迁移时机、路由、在途一致性与尾延迟”。** Libra 把请求切成 micro-request 跨实例执行；Llumnix 用 append-only 流水线迁移把停机压到约 20–30 ms；LoongServe 用弹性序列并行和 proactive migration 降低迁移通信；Connex 把 worker join/leave/migrate 时的在途 KV/stream 保护做成通信层原语。
4. **共池的“网络”不止 RDMA。** GPUWeaver 直接测量 NVLink 与 HBM、GDR 与 H2D 在 PCIe 上的竞争；TurboBus 把共置作业的空闲 PCIe 链路池化；TokenWeave/MSCCL++ 降低 TP/EP 通信对 SM 和 fabric 的占用；Turbo 把长上下文 decode 的 query 广播与 attention 聚合下沉到可编程交换机；fabric-lib 提供面向动态 KV 传输的点对点多 NIC RDMA 原语。
5. **2026 年的明显趋势**：从“调度请求”走向“调度 fabric / 带宽 / 端点”；从“平均吞吐”走向“P99、在途请求、弹性切换”；从“单机优化”走向“统一池 + 局部专用化”的混合架构。EcoServe 的 PaDG、Libra 的 micro-request、Connex 的 endpoint mobility、Unison 的 SLO 带宽调度，都是这一趋势的不同切面。

### 0.2 Top 5（如果只读五篇）

| # | 论文 | 会议/年份 | 为什么是共池必读 | 开源 |
|---|---|---|---|---|
| 1 | **EcoServe** | OSDI 2026 | 最直接的“商品集群 + PD 部分分离（PaDG）”系统：实例内时间维分离、宏实例滚动激活、避免跨实例 KV 传输 | 有 |
| 2 | **Libra** | NSDI 2026 | 最直接的“统一 GPU 池 + 细粒度请求切分 + 跨实例 KV RDMA”系统：把 P/D 不均衡变成可调度的 micro-request | 未见（承诺开源） |
| 3 | **Llumnix** | OSDI 2024 | 多实例池动态重调度的基础论文：live migration、append-only KV 流水线、约 20–30 ms 停机 | 有 |
| 4 | **GPUWeaver** | APSys 2026（Workshop） | 最直接的“共池 GPU fabric 竞争”测量与调度愿景：NVLink/HBM、GDR/H2D、PCIe/NVLink/RDMA 互相干扰 | 未见 |
| 5 | **Connex** | SIGCOMM 2026 | 最直接的“弹性池在途 KV/stream 保护”：epoch 路由、显式 handover、credit backpressure、流量类隔离 | 有 |

> 如果只读一篇：**EcoServe**。如果只读三篇：**EcoServe → Libra → GPUWeaver**。  
> 如果关心“网络协议/CC 味”更重的：**GPUWeaver → TurboBus → Turbo → Connex**。

### 0.3 三条主线

- **避免传输线**：EcoServe、Bullet、Sarathi-Serve、FastPP —— 通过时间/空间共享、chunked prefill、流水线重平衡，把 P/D 干扰留在本地，减少跨实例 KV 传输。
- **管理传输线**：Libra、Llumnix、LoongServe、Preble、LMetric\*、Connex、fabric-lib —— 在统一池内做请求切分、迁移、前缀感知路由、网络感知选路和端点移动。
- **管理共享 fabric 线**：GPUWeaver、TurboBus、TokenWeave、MSCCL++、Turbo —— 把 PCIe/NVLink/RDMA/交换机视为可调度资源，处理计算-通信竞争、在网聚合和集合通信。

---

## 1. 什么叫“PD 共池”

### 1.1 定义

本文把 **PD 共池（non-disaggregated / co-located pool）** 定义为：Prefill 与 Decode 不划分为两组长期专用的 GPU 池，而是共享同一组 GPU/实例资源。它包括四个层次：

| 层次 | 形态 | 典型问题 | 代表论文 |
|---|---|---|---|
| ① 同实例/同卡共置 | 同一 GPU/实例交替执行 prefill 和 decode，或做空间切分 | SM/HBM/PCIe 竞争；prefill 突发拉高 decode TPOT；KV 常驻本地 | EcoServe、Bullet、Sarathi-Serve、FastPP |
| ② 同池跨实例协作 | 统一 GPU 池，请求可在实例间切分、迁移、路由 | 跨实例 KV/前缀传输；前缀命中 vs 负载均衡；在途 KV 一致性 | Libra、Llumnix、LoongServe、Preble、LMetric\* |
| ③ 混部干扰 | 多个作业/多个模型/多租户共享 GPU 与 fabric | PCIe/NVLink/RDMA 竞争；GDR vs H2D；权重加载 vs 推理流量 | GPUWeaver、TurboBus、Unison、BlitzScale |
| ④ 弹性扩缩/端点移动 | worker 动态 join/leave/migrate，或副本按负载扩缩 | 在途 KV/stream 丢失；路由失效；P99 尖峰；权重传输挤占推理带宽 | Connex、Llumnix、FlexPipe、fabric-lib |

**“共池”不等于“同卡”**：同池跨实例仍然可能出现 KV 传输，但它的资源归属是统一的，调度器可以在“本地算”“切分到别的实例算”“迁移 KV”“重算前缀”之间选择。这正是它和 PD 分离的本质区别。

### 1.2 与 PD 分离的边界

| 维度 | PD 共池（本文核心） | PD 分离（本文边界对照） |
|---|---|---|
| 资源归属 | 统一 GPU 池；P/D 可按时间/空间动态共享 | Prefill 池与 Decode 池长期专用 |
| KV 传输 | 可选：能本地算就不传；需要时在池内传 | 必需：prefill 完必须把 KV 送到 decode 池 |
| 主要矛盾 | 共享资源竞争、池内路由/迁移、弹性在途 | 跨池带宽、P/D 资源配比、KV 传输延迟 |
| 典型系统 | EcoServe、Libra、Llumnix、LoongServe、Bullet | DistServe、Splitwise、Mooncake、DualPath、KVServe、ARK |
| 网络研究价值 | 计算-通信协同、fabric 调度、在途保护、SLO 带宽分配 | 大象流、ECMP 碰撞、压缩、双路径、存储 NIC 不对称 |

**为什么仍要读 PD 分离论文？** 因为共池内一旦发生跨实例 KV 传输，就会复用它们的机制：KV 压缩（KVServe）、路径避碰（ARK）、多路径/双 fabric（DualPath）、KV 全局池（Mooncake）、P/D 干扰基线（DistServe/Splitwise）。所以第 6 节把它们作为“边界对照”，而不是主表。

### 1.3 本文的“网络问题”边界

本文把以下都算作“网络相关”：

- **节点内 fabric**：PCIe、NVLink/NVSwitch、HBM 访问与 GPU 通信的相互干扰；
- **节点间 fabric**：RDMA/RoCE/InfiniBand、多 NIC 聚合、ECMP/路径碰撞、在网聚合；
- **通信原语与库**：collective、point-to-point、DeepEP/MoE dispatch-combine、TP/PP 通信；
- **KV/前缀移动**：迁移时机、迁移粒度、在途一致性、路由与负载均衡；
- **弹性与带宽分配**：权重加载、副本扩缩、worker 迁移与推理流量共享 compute network。

不算作核心但会作为相邻支撑的：纯请求调度（如 JITServe）、纯计算侧 P/D 共享（如 Bullet、Sarathi-Serve）、纯缓存/存储系统（如 Strata）。

---

## 2. PD 共池网络问题地图

| 问题 | 具体表现 | 代表论文 | 主要手段 |
|---|---|---|---|
| 同实例 P/D 干扰 | prefill 大 batch 占用 SM/HBM，decode TPOT 抖动；切换频繁 | EcoServe、Sarathi-Serve、Bullet、FastPP | 时间维分离、chunked prefill、SM masking/MPS、流水线重平衡 |
| 同池跨实例 KV/前缀移动 | 请求切分/迁移导致 KV 跨节点；前缀命中与负载均衡冲突 | Libra、Llumnix、LoongServe、Preble、LMetric\* | micro-request、live migration、弹性序列并行、E2 调度、KV\$×batch |
| 共享 GPU fabric 竞争 | NVLink 通信干扰 HBM；GDR 与 H2D 争 PCIe；PCIe 单链路瓶颈 | GPUWeaver、TurboBus、TokenWeave、MSCCL++、Turbo | fabric 感知调度、PCIe 池化、融合通信 kernel、在网聚合 |
| 池内路由/负载均衡 | 统一池内实例负载不均；前缀缓存倾斜；跨区域/跨域路由 | Preble、LMetric\*、SkyWalker、OpenTela | 前缀感知路由、selective pushing、CRDT gossip、异构调度 |
| 弹性扩缩/在途 KV | worker 加入/离开/迁移导致路由失效、P99 尖峰、KV 丢失 | Connex、Llumnix、FlexPipe、fabric-lib、Unison、BlitzScale | epoch 路由、handover、credit、RDMA 点对点、SLO 带宽分配 |
| 长上下文/缓存 I/O | KV 分散在多 GPU，decode 聚合 incast；分层缓存加载碎片化 | Turbo、Strata、TurboBus | 在网聚合、GPU-assisted I/O、cache-aware 调度、PCIe 池化 |
| 权重加载 vs 推理 | 弹性扩容时权重传输与推理共享 compute network | Unison、BlitzScale、GPUWeaver | SLO 带宽调度、干扰无关 multicast 计划、fabric 隔离 |

---

## 3. 核心 14 篇总表

> 入选标准：直接处理 PD 共池/统一 GPU 池中的共享 fabric、跨实例 KV/前缀移动、池内路由、弹性在途或长上下文通信；或虽不专门针对 P/D 两阶段，但直接作用于共池推理引擎内部的 GPU fabric/通信。  
> 会议标记：`W` 表示 Workshop；`预印本` 单独标注。核心 14 篇均为 2022–2026 年正式发表（含 Workshop）论文。

| # | 论文 | 会议/年份 | 共池网络问题 | 关键机制 | 关键结果（论文口径） | 开源 |
|---|---|---|---|---|---|---|
| 1 | **EcoServe** | OSDI 2026 | 商品集群无高带宽互连；同实例 P/D 干扰；跨实例协同 | PaDG：实例内时间维分离 + 宏实例滚动激活 + 自适应路由 + mitosis scaling | 32-GPU L20/10GbE：goodput 1.96×/1.99×/2.51×/2.40× vs vLLM/Sarathi/DistServe/MoonCake；H100 仍有竞争力 | 有 |
| 2 | **Libra** | NSDI 2026 | 统一 GPU 池；P/D 不均衡与动态负载；跨实例 micro-request KV 传输 | micro-request 任意 token 切分 + 全局/本地两级调度 + chunked KV RDMA | goodput 1.91×/1.61×；容量 1.15×–3.07×；混合负载 +74.2% | 未见（承诺开源） |
| 3 | **Llumnix** | OSDI 2024 | 多实例池动态重调度；KV 迁移与在途请求 | Gloo Send/Recv + append-only 流水线迁移 + 块融合 + 动态调度策略 | 尾延迟数量级改善；高优先级 1.5×；成本 −36%；迁移停机约 20–30 ms | 有 |
| 4 | **LoongServe** | SOSP 2024 | 长上下文；静态并行导致 P→D KV 迁移与碎片 | 弹性序列并行 ESP；proactive scale-down 复用 prefill KV；decode 通信重叠 | 吞吐 3.85× vs chunked prefill；5.81× vs PD 分离 | 有 |
| 5 | **Preble** | ICLR 2025 | 分布式前缀复用 vs 负载均衡；跨 GPU KV 迁移 | E2：exploit/explore + prompt-aware load；全局请求级 + 本地迭代级 | 平均延迟 1.5×–14.5×；p99 2×–10× | 有 |
| 6 | **LMetric\*** | OSDI 2026 | 统一实例池路由；KV\$ 命中 vs batch 负载 | 最小化 P-token × batch size；无需调参 | TTFT −92%/−39%；TPOT −24%/−51%；16×H20；已生产部署 | 有 |
| 7 | **GPUWeaver** | APSys 2026（W） | 共享 PCIe/NVLink/RDMA 竞争；GDR vs H2D；NVLink vs HBM | 应用进度/fabric 状态感知的通信注入控制 | NVLink/HBM 互扰约 20%；PD KV flow time −19.4%–34.4%；TTFT −2.4%–6.1% | 未见 |
| 8 | **TurboBus** | SIGCOMM 2026 | 共置作业 PCIe 瓶颈；单链路忙、集群链路闲 | scale-up fabric 借用空闲 PCIe；relay GPU；块级分配；size-aware 调度 | TTFT −40%；KV offload 吞吐 1.6×；训练 +7%；共置开销 <1% | 未见 |
| 9 | **Turbo** | SIGCOMM 2026 | 长上下文 KV 分散在多 GPU；decode query 广播/聚合 incast | 可编程交换机在网聚合；table-based aggregation；load-aware tree | Tofino2+8 GPU 延迟 −37%；NS-3 延迟 −99%；流量降数量级 | 有 |
| 10 | **Connex** | SIGCOMM 2026 | 弹性推理池 worker join/leave/migrate；在途 KV/stream | epoch 路由 + 显式 handover + credit backpressure + traffic class isolation | P99 尖峰 −85%；亚秒切换；100% goodput vs 0–28%；稳态开销 <5% | 有 |
| 11 | **TokenWeave** | MLSys 2026 | TP 推理通信占 9–23%；通信占 SM；短 token 难 overlap | fused AllReduce–RMSNorm；NVSHARP/Multimem；仅 2–8 SM | 延迟 1.28×；吞吐 1.19×；8×H100 | 有 |
| 12 | **MSCCL++** | ASPLOS 2026 | 推理 collective/EP 通信；异构硬件与静态 collective | 低层 primitive + DSL + collective 库；DeepEP 集成 | collective 1.7×（最高 5.4×）；推理 1.2×（最高 1.38×）；DeepSeek-V3 decode 1.31× | 有 |
| 13 | **fabric-lib** | MLSys 2026 | 动态扩缩/PD 推理点对点 KV；多 NIC；NIC 锁定 | WRITEIMM + IMMCOUNTER；多 NIC 聚合；统一 ConnectX/EFA | ConnectX-7/EFA 400 Gbps；万亿参数 RL 权重 1.3 s；动态 KV transfer | 有 |
| 14 | **FastPP** | OSDI 2026 | 商品 GPU 仅 PCIe；PP 的 prefill bubble/decode 不均衡 | greedy/predictive 动态 chunk + delay scheduling | 4×A100 40GB；TPOT/E2E −35%/−31% vs tuned PP | 有 |

---

## 4. 核心论文逐篇卡片

### 4.1 EcoServe（OSDI 2026）

**题目**：*Efficient LLM Serving on Commodity GPU Clusters with Data-Reduced Cross-Instance Orchestration*

- **共池场景**：商品 GPU 集群，节点间 10 Gbps 以太网，GPU 间 PCIe；没有 NVLink/InfiniBand。传统 NoDG 有严重 P/D 干扰，FuDG 又依赖高带宽互连。
- **网络/系统问题**：同实例内 prefill 与 decode 切换频繁，干扰 SM/HBM；跨实例若做完整 P/D 分离，KV 传输会压垮商品网络。
- **做法**：PaDG（partially disaggregated）：实例内按**时间维**把 prefill 与 decode 分开，减少切换；跨实例用**宏实例（macro instance）**滚动激活，保证任意时刻至少一个实例可接 prefill；再加自适应路由和 mitosis scaling 做细粒度扩缩。
- **关键结果**：32-GPU L20 / 10 Gbps 以太网，30B/70B 模型 goodput 分别提升 1.96×、1.99×、2.51×、2.40×（对 vLLM、Sarathi、DistServe、MoonCake）；H100/NVLink/IB 上仍有竞争力。
- **对共池的启示**：**“部分分离”是商品集群的务实解**：既不像 NoDG 那样完全混部，也不像 FuDG 那样把 KV 全部推给网络；把 P/D 分离放在时间维，把跨实例协同放在调度层。
- **局限**：主要面向商品网络；不是新的拥塞控制协议；时间维分离会引入 phase-switching 等待，需要滚动激活和 SLO slack 兜底。
- **链接**：https://www.usenix.org/conference/osdi26/presentation/du ；https://github.com/MLSysU/EcoServe

### 4.2 Libra（NSDI 2026）

**题目**：*Libra: Flexible Request Partitioning and Scheduling for Serving Unbalanced and Dynamic LLM Workloads*

- **共池场景**：统一 GPU 实例池，不预设 P/D 专用池；请求可按 token 边界切分成多个 micro-request，跨实例执行。
- **网络/系统问题**：真实负载 prompt/response 长度极不均衡，静态 colocated 或 disaggregated 都会在尾延迟和吞吐之间失衡；跨实例执行必须传 KV。
- **做法**：micro-request 抽象；全局 scheduler 选切分点并路由；本地 scheduler 组 SLO-aware batch；跨实例 KV 用 chunked KV cache transfer（RDMA）按块流水传输。
- **关键结果**：goodput 最高 1.91×/1.61×；容量 1.15×–3.07×；混合负载最高 +74.2%；A100/H100；测试床含 4×200 Gbps ConnectX-6 RoCE。
- **对共池的启示**：**统一池的关键不是“P 和 D 怎么分”，而是“请求在哪里切”**；切分让池内负载可塑，但把问题转化为 KV 传输/同步的细粒度调度。
- **局限**：截至整理时未公开代码（论文称“near future”）；micro-request 切分和跨实例同步有开销；依赖 RDMA/NVLink 与较准确的性能建模。
- **链接**：https://www.usenix.org/conference/nsdi26/presentation/ruan-libra

### 4.3 Llumnix（OSDI 2024）

**题目**：*Llumnix: Dynamic Scheduling for Large Language Model Serving*

- **共池场景**：多模型实例组成的服务池；请求可在实例间动态重调度（rescheduling），用于负载均衡、隔离、优先级和碎片整理。
- **网络/系统问题**：请求迁移时 KV cache 的传输会带来停机；长序列迁移成本高；在途请求可能完成或产生新 KV，必须保证一致性。
- **做法**：基于 Gloo `Send/Recv` 的 live migration；利用 KV append-only 特性，把已完成块的复制与 decode 计算流水重叠；块融合减少小消息；CUDA stream 管理；迁移握手/中止协议。
- **关键结果**：尾延迟改善一个数量级；高优先级请求最高 1.5×；成本节省最高 36%；迁移停机约 20–30 ms，且随序列长度增长近似常数；decode 性能差异 ≤1%。
- **对共池的启示**：**池内迁移不是“复制 KV”这么简单，而是“在途请求的状态机”**；append-only 使流水线迁移成为可能，这是共池动态调度的基础。
- **局限**：Gloo/CPU 拷贝路径，不是 RDMA-native；总复制时间仍随序列长度增长（停机常数不等于总成本常数）；没有做网络 QoS/拥塞控制。
- **链接**：https://www.usenix.org/conference/osdi24/presentation/sun-biao ；https://github.com/llumnix-project/llumnix （论文 artifact 链接 `AlibabaPAI/llumnix` 现已重定向至 `llumnix-project/llumnix-ray`）

### 4.4 LoongServe（SOSP 2024）

**题目**：*LoongServe: Efficiently Serving Long-Context Large Language Models with Elastic Sequence Parallelism*

- **共池场景**：长上下文请求；统一 elastic instances 池，按请求/阶段动态调整序列并行度（ESP），而不是固定 TP/PP 分组。
- **网络/系统问题**：长上下文下 P→D 阶段并行度变化会导致 KV 迁移；静态分组造成资源碎片和通信开销。
- **做法**：Elastic Sequence Parallelism；scale-down 时用 **proactive migration**，在 prefill 阶段就把 KV 选择性保留到新并行组，避免事后迁移；decode 通信与计算重叠。
- **关键结果**：吞吐最高 3.85× vs chunked prefill，5.81× vs PD 分离。
- **对共池的启示**：**弹性并行会制造 KV 迁移，但迁移可以前移到 prefill 的通信里“顺路完成”**；这是共池里“计算-通信协同”的典型。
- **局限**：面向长上下文和序列并行；对超大规模池的全局调度、网络拥塞隔离讨论较少。
- **链接**：https://doi.org/10.1145/3694715.3695948 ；https://github.com/LoongServe/LoongServe

### 4.5 Preble（ICLR 2025）

**题目**：*Preble: Efficient Distributed Prompt Scheduling for LLM Serving*

- **共池场景**：分布式 GPU 池；长 prompt/共享前缀场景；请求可路由到不同 GPU。
- **网络/系统问题**：前缀缓存命中要求“把请求送到缓存所在 GPU”，负载均衡又要求“送到最闲 GPU”；二者冲突会导致跨 GPU 重算或 KV 迁移。
- **做法**：E2（Exploitation + Exploration）调度：命中前缀足够长就 exploit 缓存，否则 explore 最闲 GPU；用 prompt-aware load 估算计算/驱逐/执行成本；全局请求级 + 本地迭代级两层调度。
- **关键结果**：相对 SGLang 等，平均延迟 1.5×–14.5×，p99 2×–10×；覆盖工具调用、具身 agent、代码生成、视频 QA、长文档等负载。
- **对共池的启示**：**前缀感知路由是共池的“第一层网络优化”**：尽量让 KV 不动；但必须把“重算成本/驱逐成本”算进负载，否则缓存会把池子压歪。
- **局限**：更偏请求调度，不直接做网络协议；没有显式建模 fabric 竞争；主要面向长 prompt/短输出。
- **链接**：https://proceedings.iclr.cc/paper_files/paper/2025/hash/5bc342f48de8264779952fac378f96dc-Abstract-Conference.html ；https://github.com/WukLab/preble

### 4.6 LMetric\*（OSDI 2026）

**题目**：*Simple is Better: Multiplication May Be All You Need for LLM Request Scheduling*

- **共池场景**：大规模统一实例池；路由请求到不同 serving instance；前缀缓存（KV\$）与 batch 负载同时影响性能。
- **网络/系统问题**：KV\$ 命中与负载均衡互相牵制；现有组合评分需要大量调参或硬件感知模拟器。
- **做法**：把调度分数定义为 `P-token × batch_size`：P-token 是路由到该实例后需要新 prefill 的 token 数（KV\$ 感知），batch size 是当前负载；取最小分。乘法让超参在比较中抵消，无需调参。
- **关键结果**：TTFT 降 92%/39%，TPOT 降 24%/51%（对 vLLM-v1 与生产调度器）；16×H20 实验；已在阿里云百炼生产部署；开源 `blitz-router`。
- **对共池的启示**：**共池路由不一定要复杂模拟器**；一个可解释的 KV\$ × load 指标就能同时兼顾“少搬 KV”和“别把池子压歪”。
- **局限**：主要针对请求级路由，不处理实例内 P/D 干扰；对网络拓扑/拥塞不感知；极端条件下乘法可能失效（论文给出检测条件）。
- **链接**：https://www.usenix.org/conference/osdi26/presentation/zhang-dingyan ；https://github.com/blitz-serving/blitz-router

### 4.7 GPUWeaver（APSys 2026，Workshop）

**题目**：*Unlocking Software-defined GPU Fabric Scheduling in the LLM Era*

- **共池场景**：LLM 推理中的 PD 分离、KV offload、计算-通信 overlap 等，都共享 PCIe/NVLink/RDMA fabric。
- **网络/系统问题**：现有系统把 GPU interconnects 当 best-effort；硬件仲裁会形成隐式优先级，导致通信干扰计算和其他数据移动。
- **关键测量**：NVLink 通信与 HBM 访问可互相降低约 20%；GDR 与 H2D 争用 PCIe；不同流量类之间会互相影响。
- **做法**：GPUWeaver 监控应用进度与 fabric 状态，识别竞争，动态调节通信注入；在 vLLM+Mooncake、Qwen3-8B、1.2–9.4 GB KV 的 PD case study 中验证。
- **关键结果**：PD KV transfer flow time 降 19.4%–34.4%，mean TTFT 降 2.4%–6.1%。
- **对共池的启示**：**共池的“网络”首先是 GPU fabric 的共享资源管理**；只看 NIC 带宽会漏掉 NVLink/HBM/PCIe 的耦合。
- **局限**：8 页 workshop paper，偏 vision/prototype；无明确开源；实验规模较小；控制回路需要框架级埋点。
- **链接**：https://doi.org/10.1145/3838177.3841731

### 4.8 TurboBus（SIGCOMM 2026）

**题目**：*TurboBus: Pooling PCIe Bandwidth for LLM Workloads via Scale-Up Fabrics*

- **共池场景**：同节点/同 scale-up 域内共置多个作业（包括推理与训练）；GPU 内存卸载把瓶颈推到 PCIe。
- **网络/系统问题**：单条 PCIe 链路被打满，但集群/节点内其他 PCIe 链路大量空闲；bursty、phase-driven 传输造成“个体瓶颈、集体闲置”。
- **做法**：通过 scale-up fabric（NVLink 等）让 GPU 借用邻居 GPU 的空闲 PCIe 链路；relay GPU 流式转发，块级分配，双向传输，size-aware 调度；特权 daemon 做跨作业隔离。
- **关键结果**：按需模型加载 TTFT 降最高 40%；KV-cache-offloaded 推理吞吐 1.6×；训练加速最高 7%；对共置作业开销 <1%；主测试床 DGX V100，另做 RTX 3090/H800 微基准。
- **对共池的启示**：**共池的 PCIe 也可以“池化”**；网络调度不一定在网卡，也可以在节点内 fabric 做带宽借用和隔离。
- **局限**：主要 intra-node；跨大 scale-up 域的 relay 选择留作 future work；无公开代码；特权 daemon 的生产安全/多租户隔离仍需验证。
- **链接**：https://doi.org/10.1145/3789240.3829130

### 4.9 Turbo（SIGCOMM 2026）

**题目**：*Turbo: Efficiently Serving Long-Context Large Language Models with In-Network Aggregation*

- **共池场景**：长上下文推理把 KV 分散在多 GPU；decode 阶段采用 Pass-Q（query 广播 + partial attention 聚合）。
- **网络/系统问题**：query 广播和聚合在 master GPU 处形成计算瓶颈与 traffic incast；传统 ring attention 延迟随上下文线性增长。
- **做法**：在可编程交换机做 in-network broadcast + attention aggregation；online table-based aggregation 近似非线性；rolling forward 解决 RMT 阶段限制；load-aware aggregation tree 缓解热点。
- **关键结果**：Tofino2 + 8 GPU 测试床，端到端 decode 延迟降最高 37%（vs Ring-Attention）；NS-3 大规模仿真延迟降 99%、主节点流量降 1–5 个数量级；2,352 行 P4。
- **对共池的启示**：**共池的长上下文 decode 可以把“网络”变成计算面**；在网聚合既降延迟也降 incast，但需要可编程交换机。
- **局限**：依赖 Tofino2/RMT 可编程数据面；主要针对 Pass-Q/长上下文 decode；不是通用 PD 调度器。
- **链接**：https://doi.org/10.1145/3789240.3829140 ；https://github.com/xxds-hys/turbo

### 4.10 Connex（SIGCOMM 2026）

**题目**：*Connex: Endpoint Mobility Primitives for Dynamic LLM Serving*

- **共池场景**：弹性推理 pipeline/池；worker 频繁 join、leave、migrate；token stream、activation、KV transfer 可能在途。
- **网络/系统问题**：NCCL 等 collective 假设静态拓扑；成员变化会导致路由失败、全局 barrier/communicator rebuild、P99 尖峰。
- **做法**：把 endpoint mobility 做成通信层原语：① epoch-based routing（稳定逻辑 ID + 版本化路由，无需全局协调）；② 显式 handover（序列号、幂等、选择性重传、双路径切换）；③ credit-based backpressure + traffic-class isolation。
- **关键结果**：5 节点 GPU 集群；P99 尖峰降最高 85%；亚秒级 cutover；中等负载下 100% goodput（基线 0–28%）；稳态开销 <5%。
- **对共池的启示**：**弹性共池的核心不是“加节点”，而是“在途状态不丢”**；endpoint mobility 是 PD 共池走向 serverless/elastic 的基础设施。
- **局限**：5 节点小规模；未覆盖超大规模多租户；稳态开销 <5% 仍需在生产中验证；控制面/数据面组合较复杂。
- **链接**：https://doi.org/10.1145/3789240.3829200 ；https://github.com/HeterInfra/connex

### 4.11 TokenWeave（MLSys 2026）

**题目**：*TokenWeave: Efficient Compute-Communication Overlap for Distributed LLM Inference*

- **共池场景**：张量并行（TP）推理；8×H100 DGX；prefill/decode 共用 GPU 与 NVLink/NVSwitch。
- **网络/系统问题**：TP 通信占端到端延迟 9–23%；通信 kernel 占用 SM，反而挤压计算；小 token batch 难以做通信/计算 overlap。
- **做法**：把 RMSNorm 与 AllReduce 融合成 fused AllReduce–RMSNorm kernel；利用 NVSHARP/Multimem 在 2–8 个 SM 上完成通信+归一化；支持 token splitting 等。
- **关键结果**：延迟最高 1.28× 加速；吞吐最高 1.19×；在部分设置下甚至优于“去掉所有通信”的等价模型。
- **对共池的启示**：**共池的“网络开销”也包括通信占用的 SM**；把通信做小、做融合，等于给 P/D 共置释放计算资源。
- **局限**：依赖 Hopper/Blackwell 的 NVSHARP/Multimem；主要针对 TP；MLSys 正式 PDF 下载损坏，本文数字依据 arXiv:2505.11329。
- **链接**：https://arxiv.org/abs/2505.11329 ；https://github.com/microsoft/tokenweave

### 4.12 MSCCL++（ASPLOS 2026）

**题目**：*MSCCL++: Rethinking GPU Communication Abstractions for AI Inference*

- **共池场景**：AI 推理中的 collective、MoE dispatch/combine、TP/EP；多硬件、多 NIC；同一 GPU 上计算与通信共享资源。
- **网络/系统问题**：通用 collective 库对异构硬件/动态模式支持不足；自定义通信栈快但不可移植；DeepEP 依赖 IBGDA，硬件锁定。
- **做法**：低层性能保持 primitive 接口 + 高层 DSL + 标准 collective 库；把 DeepEP 的 IBGDA 网络函数替换为 MSCCL++ `PortChannel`，使其可在更多环境运行。
- **关键结果**：collective geomean 1.7×（最高 5.4×）；AI inference 1.2×（最高 1.38×）；Llama3-70B TP=8 decode 平均 1.11× vs NCCL；DeepSeek-V3 decode 平均 1.31×、最高约 1.4×；Azure 生产使用，RCCL 采用。
- **对共池的启示**：**通信库是共池的“操作系统层”**；更高效的 collective 直接缩短 KV/activation 传输，减少对 P/D 共享 SM 和 fabric 的占用。
- **局限**：偏 GPU 通信 kernel/库；不直接做池级调度；对网络拥塞控制不感知。
- **链接**：https://doi.org/10.1145/3779212.3790188 ；https://github.com/microsoft/mscclpp

### 4.13 fabric-lib（MLSys 2026）

**题目**：*fabric-lib: RDMA Point-to-Point Communication for LLM Systems*

- **共池场景**：disaggregated inference 的动态扩缩 KV transfer、RL 权重更新、MoE dispatch/combine；需要灵活 point-to-point，而非固定 collective。
- **网络/系统问题**：现有 LLM 框架依赖 collective；NIC 实现差异大（ConnectX RC vs AWS EFA SRD）；固定成员、同步初始化、统一 buffer 不适合动态 KV/稀疏通信。
- **做法**：统一抽象：two-sided SEND/RECV + one-sided WRITEIMM；`IMMCOUNTER` 完成通知，不依赖传输有序性；透明管理每 GPU 多 NIC（EFA 4×100 Gbps 聚合到 400 Gbps）。
- **关键结果**：ConnectX-7 与 AWS EFA 均达 400 Gbps；生产系统：动态扩缩 KV transfer、万亿参数 RL 权重更新 1.3 s、MoE dispatch/combine 在 ConnectX-7 上超过 DeepEP decode 延迟、在 EFA 上首次可用。
- **对共池的启示**：**共池的 KV 传输需要“可组合的点对点原语”**；多 NIC、异构云、动态成员是现实约束，collective 不够用。
- **局限**：偏通信库；不解决路由/拥塞控制；需要应用接入；对超大规模拓扑的全局调度不涉及。
- **链接**：https://proceedings.mlsys.org/paper_files/paper/2026/file/dea9b4b6f55ae611c54065d6fc750755-Paper-Conference.pdf ；https://github.com/perplexityai/pplx-garden

### 4.14 FastPP（OSDI 2026）

**题目**：*Revisiting Pipeline Parallelism for LLM Serving*

- **共池场景**：商品 GPU/PCIe 环境；单机多 GPU 用 pipeline parallelism（PP）替代 TP；prefill/decode 共享 GPU 池。
- **网络/系统问题**：TP 在 PCIe 上通信瓶颈严重；PP 又有 pipeline bubble 和 stage 间不均衡，在线 serving 的 prefill 突发会放大 bubble。
- **做法**：greedy/predictive 动态调整 chunk size，缓解 prefill-induced bubble；delay scheduling 动态重平衡 decode workload across stages。
- **关键结果**：4×A100 40GB（PCIe）、Qwen2.5 32B/14B；TPOT 降 35%、端到端降 31%（相对调优 PP）；PP 在该设置下优于 TP。
- **对共池的启示**：**没有 NVLink 的共池，PP 可能比 TP 更合适**；但 PP 的 stage 不均衡需要动态 chunk 和延迟调度来治。
- **局限**：偏计算/流水线调度；不直接做网络协议；主要针对单机 4 GPU PCIe 环境。
- **链接**：https://www.usenix.org/conference/osdi26/presentation/hwang ；https://github.com/Sys-KU/FastPP

---

## 5. 相邻/支撑 7 篇

> 这些论文不是“网络核心”，但对理解 PD 共池的干扰来源、缓存 I/O、路由、弹性和流水线重构非常关键。部分论文偏计算侧或请求调度，已明确标注。

| # | 论文 | 会议/年份 | 为什么相邻 | 与共池网络的关系 | 开源 |
|---|---|---|---|---|---|
| 1 | **Bullet** | ASPLOS 2026 | 同 GPU 上 P/D 空间-时间共执行；compute-side | 用 SM masking + MPS 让 prefill/decode 并发，**不需要 KV transfer**；平均吞吐 1.26×、最高 1.55×；8×A100-80GB / 8×H20 | 有 |
| 2 | **Sarathi-Serve** | OSDI 2024 | chunked prefill + stall-free batching；compute-side | 把长 prefill 切块，降低同实例 P/D 干扰；Mistral-7B 2.6×、Yi-34B 3.7×、Falcon-180B 5.6× 容量 | 有 |
| 3 | **Strata** | OSDI 2026 | 分层 KV cache + GPU-assisted I/O + cache-aware 调度；storage/memory-side | 长上下文 P/D co-location 下，KV 加载碎片化会让系统 I/O-bound；TTFT 最高降 5× vs vLLM+LMCache，较 TensorRT-LLM 3.75× | 集成 SGLang，无独立仓库 |
| 4 | **SkyWalker** | EuroSys 2026 | 跨区域 prefix-aware load balancer；routing-side | 统一池跨区域路由：prefix 命中 vs 负载均衡；吞吐 1.12–2.06×、延迟 1.74–6.30× 降低、成本 −25% | 有 artifact；独立 GitHub 未核实 |
| 5 | **FlexPipe** | EuroSys 2026 | serverless 碎片集群的 inflight pipeline refactoring；elastic-side | 运行中重构 pipeline，KV cache 一致性 + RDMA 迁移；82-GPU 集群，资源效率 8.5×、延迟 −38.3%、预留 75%→30% | 未见 |
| 6 | **OpenTela** | OSDI 2026 | 去中心化、跨机构异构 GPU 池；orchestration-side | CRDT gossip 做服务发现/路由；生产 22 个月、13M 请求、15B token、142 模型、1000+ 研究者 | 有 |
| 7 | **Unison** | arXiv 预印本（2026-12） | SLO-driven 带宽调度；network-side | 弹性扩缩时权重传输与推理共享 compute network；colocated 联合 SLO 最高 1.58×、PD 分离 1.59×（vs 严格推理优先）；较 SOTA 1.33×/1.17× | 未见 |

**补充说明**

- **Bullet**：ACM 题名为 *Bullet: Boosting GPU Utilization for LLM Serving via Dynamic Spatial-Temporal Orchestration*，arXiv 题名为 *Boosting LLM Serving through Spatial-Temporal GPU Resource Sharing*。官方仓库是 `github.com/zejia-lin/Bullet`，不是 `BulletServe`。
- **Sarathi-Serve**：是“共池干扰”的经典基线，不是网络论文；但它解释了为什么网络/调度层需要处理 chunked prefill 的代价。
- **Strata**：论文明确采用 P-D co-location，把 prefill/decode 在同一 GPU 上按时间交替；重点在 host/SSD 到 GPU 的 KV 加载 I/O 与调度。
- **SkyWalker**：更像跨区域“大池”路由；与池内路由的区别是地理延迟和 prefix 局部性，但方法论（prefix-aware + selective pushing）可直接借鉴。
- **FlexPipe**：与 Connex 互补：Connex 做通信层 endpoint mobility，FlexPipe 做 pipeline 结构重构和 KV 一致性。
- **OpenTela**：更偏跨机构资源聚合/服务发现，不是单集群 P/D 调度；但它展示了“池”可以跨管理域。
- **Unison**：虽然标为预印本，但它是目前最直接讨论“权重传输 vs 推理流量共享 compute network”的论文之一；不要把它当作已核实顶会论文。

---

## 6. 边界对照 6 篇（PD 分离，不计入核心）

> 这些论文的核心场景是**专用 P 池 + 专用 D 池 + 必跨池 KV 传输**。把它们放在这里，是为了对照“共池省掉了什么、又新增了什么”，并提取可复用到共池内跨实例传输的机制。

| # | 论文 | 会议/年份 | 为什么是边界 | 可借鉴到共池的点 | 开源 |
|---|---|---|---|---|---|
| 1 | **DistServe** | OSDI 2024 | 经典 PD 分离：不同 GPU 跑 P/D，消除干扰但引入 KV 传输 | 7.4× 更多请求 / 12.6× 更紧 SLO；其“干扰基线”和 bandwidth-aware placement 是共池对照 | 有 |
| 2 | **Splitwise** | ISCA 2024 | 把 prompt/token 阶段拆到不同机器，另设 mixed pool | 1.4× 吞吐 @ 20% 更低成本；2.35× 同功耗/成本；**mixed pool** 其实是共池的过渡形态 | 未见（官方实现未核实） |
| 3 | **Mooncake** | FAST 2025（Best Paper） | PD 分离 + 全局 KV 池；KV 是跨池显式 payload | 有效请求容量 +59%–498%；全局缓存命中 2.36×、prefill 计算 −48%；Transfer Engine 87/190 GB/s；共池可复用其 KV 池/多 NIC 传输 | 有 |
| 4 | **DualPath** | SIGCOMM 2026 | PD 分离；存储 NIC 不对称；双路径绕行 | 离线吞吐 1.87×、在线 1.96×；1,152 GPU（48P96D）；存储 NIC max/avg 1.53→1.18；共池可借鉴其 fabric QoS 隔离 | 未见/未核实 |
| 5 | **KVServe** | SIGCOMM 2026 | PD/KV 分离；KV 压缩降低跨网络字节 | PD 分离 JCT 最高 9.13×；KV-disaggregated TTFT 最高 −32.8×；共池内跨实例 KV 传输可直接复用压缩策略 | 有 |
| 6 | **ARK** | NAIC 2026（SIGCOMM Workshop） | PD 分离；KV 大象流在 ECMP 下路径碰撞 | 源端口偏移 + 路径预约避免碰撞；FCT 平均/P95 最高 −27.3%/−34.0%；TTFT 最高 −12.9%；共池内跨实例 KV 可借鉴 | 未见 |

**边界对照的读法**

- **DistServe / Splitwise**：回答“为什么有人宁愿付 KV 传输代价也要分离”——因为同池 P/D 干扰太贵；这正是共池论文要解决的起点。
- **Mooncake**：回答“KV 池化 + 多 NIC + 副本/调度”能把传输做成什么样；共池若要做全局前缀缓存，这是工程基线。
- **DualPath**：回答“存储 NIC 不对称 + compute fabric 借道”的 QoS 问题；共池内多路径/多 NIC 也可用同样思路。
- **KVServe / ARK**：回答“KV 传输本身如何变少/变快”；共池内跨实例传输不是“没有”，而是“更细粒度、更随机”，这两篇的压缩和路径避碰仍然适用。
- **ARK venue 说明**：官方 NAIC 2026 program 将其列为 workshop paper；ACM DL 归入 SIGCOMM 2026 proceedings（workshop 卷），**不是 SIGCOMM 主会**。

---

## 7. 预印本与补充注记

> 以下不计入“核心 14 / 相邻 7 / 边界 6”的正式计数。它们要么是预印本，要么偏调度、要么超出 2022–2026 范围，但对共池选题有参考价值。

| 论文 | 版本/年份 | 内容与网络关联 | 关键结果 | 开源 |
|---|---|---|---|---|
| **Semi-PD** | arXiv:2504.19867（2025-04-28，预印本） | 半分离/统一存储：phase-wise disaggregated computation + unified storage；SM 级计算解耦，降低 KV 迁移 | 平均端到端延迟降 1.27×–2.58×；Llama 系列 SLO 请求量 1.55×–1.72× | 有仓库地址 `github.com/infinigence/Semi-PD`（访问曾超时，未独立核实） |
| **NetKV** | arXiv:2606.03910（2026-06-02，预印本） | PD 分离下的网络感知 decode 实例选择；network cost oracle；O(\|D\|) per-request greedy | 64-H100 流级仿真；TTFT 最高降 21.2%（vs RR）/17.6%（vs CLA\*）；SLO +20.1pp | 未见 |
| **BlitzScale** | OSDI 2025 | live model autoscaling：通过 compute network 在 GPU 间 multicast 参数；O(1) host caching；layer-level live scaling | 尾延迟较 ServerlessLLM 降最高 94%；GPU 使用时间 −49%；不加隔离时 scale 时间 1.5×、tail TBT 恶化 50% | 有 |
| **JITServe** | NSDI 2026 | SLO-aware 请求调度；imprecise request info；偏请求调度，不列网络核心 | goodput 1.4×–6.3×；资源节省 28.5%–83.2% | 有 |
| **DynaServe** | arXiv:2504.09285（2025，预印本） | Libra 前身：micro-request + 两级调度 + chunked KV transfer；非顶会 | goodput 最高 1.91×/1.61×；容量 1.15×–3.07×；混合负载 +60% | 未见 |
| **SMetric** | NSDI 2027（超出 2022–2026 范围） | Agent serving 的 session-centric 调度；PD colocation + 全局 KV tier；session turn + local KV hit | PD colocation 峰值 TPS +9%–15%；PD 分离 prefill TPS +9% | 未核实 |

**关于 Semi-PD 与 NetKV**

- **Semi-PD** 是“半分离/统一存储”路线：计算按阶段解耦，但存储统一，避免完整 KV 迁移；它既不是纯共池，也不是纯 PD 分离，适合作为“部分分离”的边界补充。
- **NetKV** 虽然场景是 PD 分离，但它证明“忽略网络项的 cache-aware 调度会随上下文变长而任意次优”；这个结论对共池内“decode 实例选择/跨实例路由”同样成立。

---

## 8. 代表论文精读

### 8.1 EcoServe：为什么“部分分离”是商品集群的答案

**问题链条**

1. 商品集群（10 Gbps 以太网、PCIe GPU）没有 NVLink/IB，FuDG 的跨实例 KV 传输会迅速打满网络。
2. NoDG 虽然不传 KV，但 prefill/decode 在同一实例内频繁切换，prefill 的大 batch 会拖慢 decode，TPOT 尾延迟恶化。
3. 于是 EcoServe 把“分离”从**空间维**（不同实例）挪到**时间维**（同一实例的不同时间片），再用跨实例滚动激活补 TTFT。

**设计要点**

- **Temporal disaggregation**：一个实例在一段时间内专注 prefill，另一段时间专注 decode，减少切换频率和互相干扰；KV 留在本地，**没有显式跨实例 KV 传输**。
- **Rolling activation**：多个实例错开 prefill 时间片，保证任意时刻至少有一个实例可接新请求；宏实例 scheduler 根据各实例状态路由。
- **Mitosis scaling**：在线扩缩时把宏实例“分裂/合并”，避免重新初始化模型（论文提到单实例从本地存储重初始化约 3 分钟）。
- **自适应调度**：根据 profiling 和 SLO 在宏实例内路由；用 saved TPOT slack 来吸收 prefill 打断。

**关键数字**

- 32-GPU L20 / 10 Gbps 以太网：goodput 1.96×（vLLM）、1.99×（Sarathi）、2.51×（DistServe）、2.40×（MoonCake）。
- H100/NVLink/IB 上仍有竞争力；论文也观察到 MoonCake 在部分模型上可持平/超过，说明高带宽下 FuDG 仍有优势。
- 测试床实际为 8 节点 64×L20，摘要给的是 32-GPU 配置结果；引用时建议注明配置。

**局限与启示**

- 不是网络 CC 论文；它通过“减少传输 + 调度”绕开网络问题。
- 时间维分离会引入 phase-switching 等待，依赖 TPOT slack 和滚动激活；对超长 prefill/极紧 TTFT 的负载需要谨慎。
- **对选题的启示**：如果目标是商品集群/企业私有集群，EcoServe 的 PaDG 是最值得复现和扩展的基线；可做“PaDG + 网络感知路由”“PaDG + 多租户隔离”“PaDG + 弹性扩缩”的增量。

### 8.2 Libra：统一池的“可塑性”来自请求切分

**问题链条**

- 真实负载中 prompt 长度和 response 长度高度可变：prefill-heavy 和 decode-heavy 请求混在一起，静态 colocated 会互相干扰，静态 disaggregated 又会让某些实例闲置。
- 如果请求只能在 P/D 边界切开，调度空间仍然有限；Libra 允许在**任意 token 边界**切成多个 micro-request。

**设计要点**

- **Micro-request**：每个请求切成多个连续 token 段，可分别放到不同 GPU 实例执行；段之间通过 KV cache 衔接。
- **两级调度**：全局 scheduler 决定切分点和 micro-request 到实例的映射；本地 scheduler 在每 GPU 上组 SLO-aware batch。
- **Chunked KV transfer**：跨实例的 KV 按 chunk 通过 RDMA 传输，尽量与计算重叠；论文提到典型 NVLink/RDMA 配置下传输开销可接受。

**关键数字**

- goodput 最高 1.91×（vs colocated）/1.61×（vs disaggregated）；容量 1.15×–3.07×；混合负载 +74.2%。
- A100/H100；测试床含 4×200 Gbps ConnectX-6 RoCE。
- 截至整理时未公开代码；论文称“will open source in the near future”。

**局限与启示**

- micro-request 切分带来更细的同步和 KV 传输；切分点选择依赖性能建模，建模误差会直接影响 SLO。
- 统一池的“网络问题”从“大块 KV 跨池传输”变成“大量中小块 KV 在池内随机传输”，对路由、拥塞和尾延迟提出更高要求。
- **对选题的启示**：Libra 的 micro-request 是共池调度的上限形态；可研究“网络感知切分点”“KV 传输 QoS”“切分/迁移的联合优化”。

### 8.3 Llumnix：迁移的停机为什么能压到 20–30 ms

**问题链条**

- 多实例池中，请求的负载/优先级/资源碎片会动态变化；静态调度会导致排队和尾延迟。
- 迁移请求的难点是 KV cache：它随 decode 不断增长，直接“停下来拷贝”会产生随序列长度增长的停机。

**设计要点**

- **Append-only 流水线**：已生成的 KV 块不再修改，可以边计算边复制；只有最后一轮的少量新块需要“停下来”复制，所以停机近似常数。
- **Gloo Send/Recv**：用 Gloo 在 CPU 内存间传输 KV；虽然比 GPU 直连慢，但通过流水线隐藏，且实现简单、可移植。
- **块融合**：把许多小块合并成大块再发送，减少小消息开销。
- **迁移握手**：source/destination 之间处理预分配、ACK/ABORT、请求完成或中止等边界情况。

**关键数字**

- 迁移停机约 20–30 ms，随序列长度增加近似常数；decode 性能差异 ≤1%。
- 尾延迟改善一个数量级；高优先级请求最高 1.5×；成本节省最高 36%。

**局限与启示**

- 总复制时间仍随序列长度增长；Gloo/CPU 路径不是 RDMA-native；没有网络 QoS/拥塞控制。
- **对选题的启示**：共池迁移的核心指标是“停机”和“在途一致性”，不是“总复制带宽”；可以把 append-only 流水线与 RDMA、多 NIC、credit-based 流控结合，做“共池迁移的网络层优化”。

### 8.4 GPUWeaver：共池 fabric 的竞争是“跨层”的

**问题链条**

- LLM 推理的通信不再只是“网卡带宽”：NVLink 通信会干扰 HBM 访问；GDR 会与 H2D 争 PCIe；不同流量类在硬件仲裁下会互相影响。
- 现有系统把 GPU interconnects 当 best-effort，导致“通信压计算”或“数据移动压通信”。

**设计要点**

- 监控应用进度 + fabric 状态，识别竞争；
- 动态调节通信注入（pacing/throttling/优先级）；
- 在 vLLM+Mooncake 的 PD case study 中，把 KV transfer 作为可调流。

**关键数字**

- NVLink 通信与 HBM 访问可互降约 20%；
- PD KV transfer flow time 降 19.4%–34.4%；mean TTFT 降 2.4%–6.1%；
- 1.2–9.4 GB KV，Qwen3-8B，vLLM+Mooncake。

**局限与启示**

- Workshop paper，原型/vision 为主；实验规模小；无明确开源。
- **对选题的启示**：共池网络研究不能只看 NIC；需要把 NVLink、HBM、PCIe、RDMA 放在同一个资源模型里；跨层遥测和通信注入控制是空白。

### 8.5 Connex：弹性共池需要“端点移动”原语

**问题链条**

- 弹性推理中，worker 会 join/leave/migrate；NCCL 假设静态拓扑，成员变化会导致全局 stop-the-world、路由失败和 P99 尖峰。
- 在途的 token stream、activation、KV transfer 不能因为迁移而丢失/乱序/重复。

**设计要点**

- **Epoch routing**：逻辑 endpoint ID 稳定，物理地址/epoch 可更新；消息带 epoch，接收端可检测过期路由，无需全局 barrier。
- **Explicit handover**：序列号 + 幂等 + 选择性重传 + 双路径 cutover；相邻 stage 本地完成 handover，不用 drain 整个 pipeline。
- **Credit-based backpressure + traffic-class isolation**：接收端按 GPU buffer/计算节奏发 credit；latency-critical token 流与 background KV 传输分队列，避免 churn 干扰。

**关键数字**

- 5 节点 GPU 集群；P99 尖峰降最高 85%；亚秒 cutover；中等负载 100% goodput（基线 0–28%）；稳态开销 <5%。

**局限与启示**

- 规模较小；控制面/数据面组合复杂；未覆盖超大规模多租户；稳态开销仍需生产验证。
- **对选题的启示**：共池的弹性不是“加副本”那么简单；需要通信层提供 endpoint mobility、在途一致性和流量隔离；这与 Llumnix 的迁移、FlexPipe 的 pipeline 重构互补。

---

## 9. 选读路线

### 9.1 按时间预算

| 预算 | 读什么 | 目标 |
|---|---|---|
| 1 小时 | EcoServe → Libra → GPUWeaver | 建立“共池问题地图”：部分分离、统一池切分、共享 fabric 竞争 |
| 半天 | 上述 + Llumnix、LoongServe、Preble、LMetric\*、Connex、TurboBus | 理解迁移、弹性并行、路由、在途保护和 PCIe 池化 |
| 2–3 天 | 核心 14 篇 + 相邻 7 篇 | 形成完整选题/复现判断 |
| 一周 | 再加边界 6 篇 + 预印本注记 | 能对比 PD 分离与共池的取舍，找到增量创新点 |

### 9.2 按角色

- **网络/拥塞控制背景**：GPUWeaver → TurboBus → Turbo → TokenWeave/MSCCL++ → Connex → Unison。
- **LLM serving 系统背景**：EcoServe → Libra → Llumnix → Preble → LMetric\* → Connex。
- **存储/KV 背景**：Strata → Llumnix/LoongServe → TurboBus → fabric-lib →（边界）Mooncake/DualPath/KVServe。
- **弹性/Serverless 背景**：Unison → BlitzScale → Connex → FlexPipe → OpenTela。
- **体系结构/测量背景**：GPUWeaver → TurboBus → TokenWeave → MSCCL++ → FastPP。

### 9.3 如果要做题：值得关注的空白

1. **跨层遥测与资源模型**：把 NVLink/HBM/PCIe/RDMA/NIC 的竞争统一建模；GPUWeaver 只是起点。
2. **SLO-aware fabric 调度**：在共池内同时满足 TTFT/TPOT、迁移在途、权重加载；Unison 的带宽分配可扩展到节点内 fabric。
3. **KV 迁移的 QoS/拥塞控制**：Llumnix 的 append-only + Connex 的 credit/流量类 + ARK 的路径避碰，三者尚未合并。
4. **micro-request 的网络感知切分**：Libra 的切分点只看计算/负载，未显式建模网络拓扑和拥塞。
5. **在网聚合与共池调度**：Turbo 的 in-network aggregation 如何与统一池的 P/D 调度、KV 路由协同。
6. **部分分离的通用化**：EcoServe 的 PaDG 能否从商品集群扩展到异构池、多租户、跨区域。
7. **弹性共池的评测基准**：需要同时包含 P/D 干扰、KV 迁移、成员变化、权重加载的 trace 和 SLO 指标。

---

## 10. 开源与链接汇总

### 10.1 核心 14 篇

| 论文 | 会议/年份 | 链接 | 开源 |
|---|---|---|---|
| EcoServe | OSDI 2026 | https://www.usenix.org/conference/osdi26/presentation/du | https://github.com/MLSysU/EcoServe |
| Libra | NSDI 2026 | https://www.usenix.org/conference/nsdi26/presentation/ruan-libra | 未见（论文称 near future） |
| Llumnix | OSDI 2024 | https://www.usenix.org/conference/osdi24/presentation/sun-biao | https://github.com/llumnix-project/llumnix |
| LoongServe | SOSP 2024 | https://doi.org/10.1145/3694715.3695948 | https://github.com/LoongServe/LoongServe |
| Preble | ICLR 2025 | https://proceedings.iclr.cc/paper_files/paper/2025/hash/5bc342f48de8264779952fac378f96dc-Abstract-Conference.html | https://github.com/WukLab/preble |
| LMetric\* | OSDI 2026 | https://www.usenix.org/conference/osdi26/presentation/zhang-dingyan | https://github.com/blitz-serving/blitz-router |
| GPUWeaver | APSys 2026（W） | https://doi.org/10.1145/3838177.3841731 | 未见 |
| TurboBus | SIGCOMM 2026 | https://doi.org/10.1145/3789240.3829130 | 未见 |
| Turbo | SIGCOMM 2026 | https://doi.org/10.1145/3789240.3829140 | https://github.com/xxds-hys/turbo |
| Connex | SIGCOMM 2026 | https://doi.org/10.1145/3789240.3829200 | https://github.com/HeterInfra/connex |
| TokenWeave | MLSys 2026 | https://arxiv.org/abs/2505.11329 | https://github.com/microsoft/tokenweave |
| MSCCL++ | ASPLOS 2026 | https://doi.org/10.1145/3779212.3790188 | https://github.com/microsoft/mscclpp |
| fabric-lib | MLSys 2026 | https://proceedings.mlsys.org/paper_files/paper/2026/file/dea9b4b6f55ae611c54065d6fc750755-Paper-Conference.pdf | https://github.com/perplexityai/pplx-garden |
| FastPP | OSDI 2026 | https://www.usenix.org/conference/osdi26/presentation/hwang | https://github.com/Sys-KU/FastPP |

### 10.2 相邻/支撑 7 篇

| 论文 | 会议/年份 | 链接 | 开源 |
|---|---|---|---|
| Bullet | ASPLOS 2026 | https://doi.org/10.1145/3779212.3790135 | https://github.com/zejia-lin/Bullet |
| Sarathi-Serve | OSDI 2024 | https://www.usenix.org/conference/osdi24/presentation/agrawal | https://github.com/microsoft/sarathi-serve |
| Strata | OSDI 2026 | https://www.usenix.org/conference/osdi26/presentation/xie-zhiqiang | 集成 SGLang；无独立仓库 |
| SkyWalker | EuroSys 2026 | https://doi.org/10.1145/3767295.3769353 | 有 artifact：https://doi.org/10.5281/zenodo.17155984 ；独立 GitHub 未核实 |
| FlexPipe | EuroSys 2026 | https://doi.org/10.1145/3767295.3769316 | 未见 |
| OpenTela | OSDI 2026 | https://www.usenix.org/conference/osdi26/presentation/yao | https://github.com/eth-easl/opentela |
| Unison | arXiv:2612.16457（预印本） | https://arxiv.org/abs/2612.16457 | 未见 |

### 10.3 边界对照 6 篇

| 论文 | 会议/年份 | 链接 | 开源 |
|---|---|---|---|
| DistServe | OSDI 2024 | https://www.usenix.org/conference/osdi24/presentation/zhong-yinmin | https://github.com/LLMServe/DistServe |
| Splitwise | ISCA 2024 | https://doi.org/10.1109/ISCA59077.2024.00019 | 未见（官方实现未核实） |
| Mooncake | FAST 2025 | https://www.usenix.org/conference/fast25/presentation/qin | https://github.com/kvcache-ai/Mooncake |
| DualPath | SIGCOMM 2026 | https://arxiv.org/abs/2602.21548 | 未见/未核实 |
| KVServe | SIGCOMM 2026 | https://arxiv.org/abs/2605.13734 | https://github.com/hpdps-group/KVServe |
| ARK | NAIC 2026（SIGCOMM Workshop） | https://doi.org/10.1145/3789240.3828750 | 未见 |

### 10.4 补充/预印本

| 论文 | 版本/年份 | 链接 | 开源 |
|---|---|---|---|
| Semi-PD | arXiv:2504.19867 | https://arxiv.org/abs/2504.19867 | https://github.com/infinigence/Semi-PD （访问曾超时，未独立核实） |
| NetKV | arXiv:2606.03910 | https://arxiv.org/abs/2606.03910 | 未见 |
| BlitzScale | OSDI 2025 | https://www.usenix.org/conference/osdi25/presentation/zhang-dingyan | https://github.com/blitz-serving/blitz-scale |
| JITServe | NSDI 2026 | https://www.usenix.org/conference/nsdi26/presentation/zhang-wei | https://github.com/UIUC-MLSys/JITServe |
| DynaServe | arXiv:2504.09285 | https://arxiv.org/abs/2504.09285 | 未见 |
| SMetric | NSDI 2027（超出范围） | https://arxiv.org/abs/2607.08565 | 未核实 |

---

## 11. 检索局限与待核实

1. **时间范围**：主表聚焦 2022–2026 年正式发表论文；SMetric 为 NSDI 2027（2026 年接收），仅作补充注记，不计入统计。
2. **Workshop 标注**：GPUWeaver 为 APSys 2026 Workshop；ARK 为 NAIC 2026（SIGCOMM Workshop）。它们不是主会论文，已在正文和表中明确标注。
3. **预印本**：Unison（arXiv:2612.16457）、Semi-PD（arXiv:2504.19867）、NetKV（arXiv:2606.03910）、DynaServe（arXiv:2504.09285）均未核实顶会 venue；引用时请标注“预印本”。
4. **ARK venue**：NAIC 2026 官方 program 列为 workshop；ACM DL 的 SIGCOMM 2026 proceedings 也收录了 workshop 论文。**不要写成 SIGCOMM 主会**。
5. **Libra 开源**：论文正文称“will open source in the near future”，截至整理时未找到公开仓库；后续可能已发布，引用前请复核。
6. **SkyWalker 代码**：论文称 open-source，且有 Zenodo artifact；但未核实到独立官方 GitHub 仓库。不要将无关的 `fzwark/KVRouting` 当作 SkyWalker。
7. **Semi-PD 仓库**：检索到 `github.com/infinigence/Semi-PD`，但直接访问曾超时；代码可用性/版本未独立核实。
8. **TokenWeave 版本**：MLSys 2026 正式 PDF 下载损坏；本文数字依据 arXiv:2505.11329。引用正式版时请核对最终 camera-ready。
9. **指标不可直接横比**：不同论文的 GPU 型号、网络带宽、模型、数据集、SLO、baseline 差异很大；表中的倍数只表示“论文口径”，不能跨论文直接排名。
10. **覆盖范围**：本文以“PD 共池/统一池”为主线，不追求收录所有推理网络论文；纯 PD 分离、纯训练网络、纯存储系统只在边界/支撑位置出现。更完整的 319 篇清单见主报告。

---

## 12. 一句话总结

**PD 共池的网络研究，短期看“少搬 KV”（EcoServe/Bullet/Sarathi），中期看“搬得聪明”（Libra/Llumnix/Preble/LMetric\*/Connex），长期看“把 GPU fabric 当可调度资源”（GPUWeaver/TurboBus/Turbo/MSCCL++/TokenWeave/Unison）。**
