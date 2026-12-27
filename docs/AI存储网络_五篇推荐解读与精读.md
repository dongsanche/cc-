# AI 集群存储网络：五篇推荐论文解读 + DualPath / 3FS 精读

> 配套文档：
> - 推荐清单：`/home/cc/AI集群存储网络_推荐论文.md`
> - 主调研报告：`/home/cc/AI集群拥塞与流控_完整调研报告.md`（319 篇）
>
> 说明：推荐清单第 5 行是 **3FS / FalconFS** 两个互补系统。本文以 **3FS** 为第 5 篇主讲，FalconFS 作为同一存储层的补充对比。
>
> 论文版本口径：
> - Mooncake：FAST 2025，Best Paper。
> - DualPath：SIGCOMM 2026；本文精读所据正文为 arXiv:2602.21548 版本，标题为 *DualPath: Breaking the Storage Bandwidth Bottleneck in Agentic LLM Inference*（SIGCOMM program 中的标题为 *DualPath: Accelerating Agentic LLM Inference by Harvesting Disaggregated KV-Cache Storage I/O*）。
> - AITURBO：FAST 2026。
> - Checkmate：NSDI 2026。
> - 3FS：本文所据为 2026 年 “Deployed System: 3FS: A High-Bandwidth Distributed File System for AI Infrastructure” 论文；截至整理时未在 FAST'26 / NSDI'26 / ATC'25 / OSDI'25 program 中核实到该标题，引用时建议以 3FS 仓库与论文 PDF 为准。SC'24 对应的是 **Fire-Flyer AI-HPC** 论文。
> - FalconFS：NSDI 2026。

---

## 0. 五篇总览

五篇串成一条链：

**存储底座（3FS / FalconFS）→ 存储层借用计算网（AITURBO）→ KV 全局池化（Mooncake）→ KV 双路径跨网（DualPath）→ Checkpoint 网络内复制（Checkmate）**

| 论文 | 解决的核心瓶颈 | 关键手段 | 对存储网络 / 流控的启示 |
|---|---|---|---|
| **Mooncake** | KV Cache 容量与跨节点传输 | 全局 KV 池、Conductor 调度、Transfer Engine 多 NIC RDMA | 把 KV 当可调度存储对象；用副本、多路径和调度规避热点，而非新 CC |
| **DualPath** | Prefill 侧存储 NIC 饱和、Decode 侧闲置 | storage→decode→compute fabric RDMA→prefill 双路径 + VL/TC 隔离 | 存储带宽按 engine 不对称；计算网可作第二存储路径，但必须做 QoS 隔离 |
| **AITURBO** | 分离式存储带宽贵、应用层优化重复 | compute fabric staging + grouped I/O + 去重 + 规划型负载均衡 | 存储层做全局流量工程；计划型调度可替代部分反应式 CC |
| **Checkmate** | Checkpoint 每轮拷贝/写存储造成训练停顿 | 梯度网络内多播 + CPU shadow 重放 optimizer + PFC/专用端口 | 把 checkpoint 从存储写事件变成网络复制事件；无损隔离靠 PFC |
| **3FS / FalconFS** | 超大规模 checkpoint / KV 的带宽、一致性、成本；小文件元数据 | FUSE 数据解耦、FoundationDB、CRAQ、BIBD、EC、接收端 grant；无状态客户端 + 服务端路径解析 | 存储网络拥塞常表现为 incast、EC 恢复和元数据问题；应用层 credit 很有效 |

**三点总结**

1. 这五篇里没有一篇提出“新的通用拥塞控制算法”。它们解决拥塞的方式是：**削峰**（去重 / 压缩 / 缓存）、**绕路**（compute fabric 双路径）、**隔离**（VL / PFC / QoS）、**授权**（3FS grant）、**放置**（副本 / BIBD / EC）。这说明存储网络的 CC 研究仍有很大空间：跨存储 / 计算 fabric 的端到端 CC、SLO 感知的 KV 流调度、PFC 与上层 credit 的协同、EC 恢复流量与前台 I/O 的隔离，都是可做的题。
2. **KV Cache 和 checkpoint 的流量性格完全不同**：KV 是随机块读、长尾复用、TTFT 敏感、重缓存和预取；checkpoint 是大块顺序写、突发、可去重 / 压缩 / EC、可异步甚至可搬到 shadow 内存。
3. 按“存储网络”选题的精读顺序建议：**3FS（先理解生产存储底座和 incast/grant）→ Mooncake（KV 池化与 Transfer Engine）→ DualPath（跨 fabric 双路径与隔离）→ AITURBO（存储层 grouped I/O 与规划）→ Checkmate（网络内 checkpoint）**。

---

## 1. Mooncake（FAST 2025，Best Paper）

**一句话**：把 KV Cache 当成“一等存储对象”，用全局分布式缓存池 + 以 KV 为中心的调度，把 LLM 服务从“算不动”变成“用存储换计算”。

**问题**
- Prefill 计算密集、Decode 内存 / 延迟敏感，混部会互相干扰。
- 多轮对话、长上下文、Agent 场景中前缀高度复用，但单机 HBM/DRAM 容量有限。
- 本地缓存容量不足：LLaMA3-70B 每 token 约 320 KB，1 TB DRAM 只能存约 300 万 token，远达不到理论命中率。

**核心设计**
- **PD 分离 + 全局 KV 池**：Prefill 和 Decode 分池，同时把 GPU 集群里闲置的 CPU、DRAM、SSD、RDMA NIC 组织成 `Mooncake Store`，做跨节点 KV 缓存池。
- **Conductor 全局调度**：对每个请求，综合“前缀命中长度 + 预填充队列时间 + KV 传输时间”估算 TTFT，选择 prefill/decode 实例；命中不够就重算，SLO 无法满足则直接拒绝。
- **热点副本与负载均衡**：热点 KV block 自动复制到多个 prefill 节点；冷 block 按 LRU 淘汰。
- **Transfer Engine**：多 RDMA NIC 聚合、拓扑感知路径选择、16 KB 切片、endpoint 池化、故障时切换路径；支持 DRAM↔DRAM、GPU↔GPU，使用 RoCEv2。
- **长上下文 Prefill**：用 chunked pipeline parallelism（CPP）把长请求分块流水，减少跨节点通信和对 KV 传输的干扰。

**关键结果**
- 有效请求容量提升 **59%–498%**；Kimi 生产集群 A800/H800 分别多处理 **115% / 107%** 请求，日均 **1000 亿+ token**。
- 全局缓存相对本地缓存，命中率最高 **2.36×**，prefill 计算时间最多降低 **48%**。
- Transfer Engine 在 4×200 Gbps 和 8×400 Gbps 下达到 **87 GB/s / 190 GB/s**，约为 TCP 的 **2.4× / 4.6×**。
- 128k token 输入、95% 前缀命中时，prefill 时间降低 **92%**，TTFT 降低 **86%**。

**怎么读 / 局限**
- 没有发明新的拥塞控制算法；拥塞主要靠“副本 + 多路径 + 调度 + 足够的 NIC 带宽”规避。论文明确建议单 A800 至少 **100 Gbps** 网络带宽。
- Transfer Engine 是独立可复用的，也被 Moonshot 的 checkpoint 传输服务使用。
- 局限：依赖高带宽 RDMA/RoCE 和较大的 DRAM/SSD 缓存池；Conductor 的全局元数据 / 调度扩展性、多租户隔离、细粒度拥塞控制都不是重点。

**链接**：https://www.usenix.org/conference/fast25/presentation/qin ；https://arxiv.org/abs/2407.00079 ；https://github.com/kvcache-ai/Mooncake

---

## 2. DualPath（SIGCOMM 2026）— 摘要

**一句话**：Agentic 推理里 KV Cache 加载是主瓶颈；DualPath 让 Decode 节点也帮忙读存储，再通过计算网 RDMA 转给 Prefill，把“Prefill 侧存储 NIC 饱和、Decode 侧存储 NIC 闲置”的不对称打平。

- **问题**：多轮 Agent 轨迹平均 157 轮、上下文 32.7k、每轮 append 429 token，KV 命中率约 98.7%，性能由 KV 读取 I/O 而非计算决定；PD 分离下默认由 Prefill 从存储读 KV，Prefill 的 S-NIC 打满、Decode 的 S-NIC 大量空闲。
- **设计**：新增 `storage → Decode buffer → RDMA over compute network → Prefill HBM` 路径；所有 GPU H2D/D2H 走与 GPU 配对的 CNIC，从而用计算网 QoS 统一隔离；PE/DE 全局调度；layer-wise prefill。
- **结果**：离线吞吐最高 1.87×，在线平均 1.96×；存储 NIC max/avg 从 1.53 降到 1.18；最大 1,152 GPU（48P96D）。
- **详细精读见第 6 节。**

**链接**：https://conferences.sigcomm.org/sigcomm/2026/program/papers/ ；https://arxiv.org/pdf/2602.21548

---

## 3. AITURBO（FAST 2026）

**一句话**：云存储层直接“借用”加速器之间的高带宽计算 Fabric，并通过 grouped I/O API 在存储层透明地做去重、分阶段、负载均衡的读写计划。

**问题**
- AI 作业（checkpoint 写、checkpoint 读、KV Cache 读）是典型的大块、突发、可异步 I/O；在华为云，AI 作业已占本地数据中心 **10%+** 的存储带宽。
- 分离式存储有两个硬约束：后端存储带宽按需扩容很贵；前端每个节点只有少量 S-NIC，带宽远低于计算 Fabric。
- 应用层优化重复且脆弱：Megatron 为 checkpoint 写了约 **2,228 行**优化代码。

**核心设计**
- **两个洞察**：AI 作业时 host DRAM 和 compute fabric 往往闲置，可拿来当高速 staging buffer；存储层比应用更了解存储拓扑，只要应用告诉它“这是一个 group 的 I/O”，存储层就能全局规划。
- **Grouped I/O API**：`group_getfile` / `group_putfile` 这类接口，让一组 XPU 的读写作为整体提交。
- **Grouped Write**：BLAKE3 checksum 做 chunk 级去重；用双线性规划求最小传输时间的写计划（约束包括每节点出入带宽、链路带宽、DRAM buffer 容量）；写计划缓存复用、流水线执行；不需要持久化时可只写 DRAM。
- **Grouped Read**：只从存储读一份重复数据，再通过 compute fabric 广播给其他节点（串行转发链对 bulk 传输接近最优）；支持基于 group read 的分布式缓存。
- **系统组件**：job controller、staging buffer manager、communicator；用 P2P RDMA QP 替代 NCCL communicator；tensor-native 文件类型避免序列化。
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
- 局限：只适合大块传输，小 I/O 收益有限；QoS 只用了硬件最低优先级，同 XPU 上作业共置的复杂隔离留作未来工作；DRAM-only checkpoint 的持久性 / 损坏文件处理是额外代价；写计划依赖去重模式和拓扑假设；评测规模到 64 XPU，生产主要覆盖训练，推理还在扩展中。

**链接**：https://www.usenix.org/conference/fast26/presentation/hao

---

## 4. Checkmate（NSDI 2026）

**一句话**：Checkpoint 不一定非要 GPU 拷贝、再写存储；数据并行训练里梯度本来就在网络上，用可编程交换机多播一份给 CPU shadow 集群，让 CPU 重放 optimizer step，就能做到“每轮 checkpoint 且训练不停顿”。

**问题**
- 传统 checkpoint 是 copy-persist：GPU → CPU/DRAM → 存储，带来 GPU 停顿；异步、分片、Gemini 等只能缓解，无法消除。
- LLaMA3-405B 在 16K GPU 上训练，30 分钟一次 checkpoint，单次故障平均重复 **4,096 GPU-hours**；Meta 报告 419 次故障，浪费算力可达 **170 万 GPU-hours**。即使最优频率（每 32 轮）也仍浪费 **30 万+ GPU-hours**，约 **330 万美元**。

**核心设计**
- **两个洞察**：模型更新是确定性的（旧模型状态 + 梯度 + optimizer step = 新状态）；DP 训练中梯度每轮本来就在网络上 AllReduce。
- **网络内多播**：
  - 训练节点给最终归约梯度打 1-bit tag；用 heartbeat 式 tagging 把 tag 分散到 AllGather 的多个 round，保证每个梯度块恰好被标记一次，避免 n 路 incast。
  - ToR 可编程交换机识别 tag，把梯度多播给训练对端 + 对应 shadow 节点；普通流量按 L2 正常转发。
  - 交换机重写 TCP option 里的 sequence number，让 shadow 节点把镜像流看成连续 TCP 流；shadow 按 NCCL 的确定性顺序重组 bucket、映射到模型层。
- **Shadow 集群**：CPU 节点只跑 optimizer step，不做 forward/backward；optimizer 可跨多个 shadow 节点分片；shadow 节点配双 NIC，避免两个边界 rank 同时发送造成瓶颈。
- **可靠性与隔离**：给 shadow 连接启用 PFC，保证 tagged 梯度不丢；shadow 走专用交换机端口 / 额外端口，和训练流量隔离；多播只在 ToR 复制，额外网络资源在 16K GPU、128 DP group 下约 **256 条多播流、<0.8%**。
- **恢复**：shadow 节点保存模型参数和 optimizer 状态；超时后 consolidate 成完整 checkpoint，再提供给训练节点恢复。

**关键结果**
- 每轮 checkpoint 时训练吞吐与“无 checkpoint”基线持平。
- 相比 CheckFreq：checkpoint 频率高 **5–34.5×**，每次故障重复工作少 **80%–97.1%**；相同频率下吞吐高 **1.3–6.5×**。
- 相比 Gemini 的每轮 checkpoint：平均吞吐高 **1.32–2.7×**。
- 小模型 checkpoint 时间可低至 **25 ms**（ResNet50）；GPT2-1.5B、GPT3-XL 在 **600 ms** 内完成。
- 论文模拟：16K GPU、54 天、0.5% 故障率下节省 **7 万 GPU-hours**；405B 场景 shadow 消耗约 **16.6 万 CPU-node-hours**，把浪费 GPU 时间从 30 万+ 小时降到 **4,367 小时**，节省约 **260 万美元**。

**怎么读 / 局限**
- 这是“网络即 checkpoint fabric”的代表作：把 checkpoint 从“存储写事件”变成“网络多播 + CPU 重放”，直接消除了每轮 checkpoint 的存储写突发。
- 但不是“零成本”：需要可编程交换机、额外 shadow CPU 集群、额外交换机端口和 PFC 配置；shadow 内存不是持久存储，最终仍需落盘；依赖 DP 梯度语义和确定性 optimizer；论文是 16 节点原型 + 大规模模拟，真实 16K 规模下的交换机状态、PFC 背压、shadow 故障域、多租户隔离还需要验证。
- 从拥塞控制角度看，它用 **PFC + 专用端口 + 多播** 做无损隔离，而不是端到端 CC；PFC 的 head-of-line / 背压扩散和死锁风险是工程上需要重点关注的点。

**链接**：https://github.com/hipersys-team/checkmate

---

## 5. 3FS / FalconFS（存储底座）

**一句话**：3FS 是为 AI 基础设施从头设计的超带宽分布式文件系统，用 FUSE 兼容性 + 共享内存零拷贝数据面 + FoundationDB 元数据 + RDMA/SSD + BIBD 布局 + EC，把 checkpoint 和 100 PiB 级 KV Cache 的吞吐与成本同时压下来。FalconFS 则是同一层的“元数据面 / 小文件”补充。

**问题**
- 数据预处理：PiB 级中间结果反复读写。
- 模型 checkpoint：DeepSeek-V4-Pro 单次约 **10 TiB**，每 **5–20 分钟**写一次；同时可能有几十个训练 / 评测任务并发读 checkpoint。
- KV Cache：上下文最长到 1M token；chatbot 的 KV block 复用间隔 P99 **>12 小时**，需要 **100 PiB** 级 SSD 容量才能把命中率维持在 95% 以上。

**核心设计**
- **数据解耦的 FUSE 客户端**：元数据和 POSIX 操作走 FUSE；性能关键的数据 I/O 走共享内存 `Iov`/`Ior` 接口，绕过 FUSE kernel 和额外拷贝；用 `FUSE_RELEASEDIR` 信号回收应用崩溃后的共享内存资源。
- **元数据**：FoundationDB 提供 SSI 事务；元数据服务无状态；只读 open 不持久化 fd；文件 size/mtime 更新在客户端聚合、每 5 秒批量上报；同一 inode 的更新用 rendezvous hashing 路由到固定元数据服务，减少事务冲突。
- **数据布局**：文件切成固定 chunk（默认 512 KiB，范围 64 KiB–64 MiB）；**BIBD chain table** 使每个节点出现在相同数量的 chain 中、每对节点共同出现在相同数量的 chain 中；**CRAQ 式链复制**读可走任意副本；**best-effort EC**（8+2 / 4+2）；部分更新先转回复制。
- **网络与流控**：读用 chunk server 发起的 **RDMA WRITE**，写用 chunk server 发起的 **RDMA READ**；接收端 **grant** 限制每个客户端并发 in-flight 接收请求为 **32**；写方向限制每个 chunk server 的并发 in-flight RDMA read 数量。
- **KV Cache 存储**：KV block 按前缀 hash 索引，128 token 一块，复用 chunk server 的 RocksDB 做索引；LRU + `fallocate(PUNCH_HOLE)` 淘汰；EC 10+2 / 4+2；不做显式 TTL。

**关键结果**
- 部署规模：约 **1 EiB** 总数据，其中 **100 PiB** KV Cache；KV 实例 300 个存储节点，通用实例 240 个节点。
- KV 读带宽平均 **6.3 TiB/s**、峰值 **10.8 TiB/s**；写平均 **530 GiB/s**、峰值 **858 GiB/s**；每个请求读齐 KV 的中位延迟 **14.7 ms**。
- KV 命中率 **94.1%–96.2%**（日级），周级平均约 95%–97.6%；观测 TTL 至少 **2.7 天**（API）/ **7.7 天**（chatbot）。
- GraySort 110.5 TiB 数据 **30 分 14 秒**，3.66 TiB/min。

**FalconFS（NSDI 2026）补充**
- 华为自动驾驶 DL 流水线的分布式文件系统，生产 **10,000 NPU 运行一年**。
- 问题：DL 训练是“小文件 + 超大目录树 + 随机遍历 + 突发访问 + 客户端内存紧张”；有状态客户端缓存元数据会吃掉大量客户端内存（10 亿目录缓存 10% 就要每节点 80 GiB）。
- 设计：**无状态客户端**，路径解析全部放服务端；**混合元数据索引**（常见情况按文件名哈希，热点 / 哈希不均用 exception table 做 path-walk 或 overriding 重定向）；**惰性命名空间复制**（所有 MNode 持有目录树，inode 分片）；并发请求合并；VFS shortcut 兼容 Linux。
- 结果：相对 CephFS/Lustre，小文件读写吞吐最高 **5.72×**，DL 训练吞吐最高 **12.81×**；单节点读约 43 GiB/s、写约 16 GiB/s。
- 和 3FS 的分工：3FS 是“大块数据面带宽 + checkpoint/KV”，FalconFS 是“元数据面 + 小文件 / 随机遍历”。

**链接**：https://github.com/deepseek-ai/3FS ；https://github.com/falcon-infra/falconfs

---

# 6. DualPath 精读

> 论文：*DualPath: Breaking the Storage Bandwidth Bottleneck in Agentic LLM Inference*（SIGCOMM 2026；arXiv:2602.21548）
> 作者单位：北京大学、清华大学、DeepSeek-AI。

## 6.1 问题：为什么 Agentic 推理会卡在存储网络上

**工作负载特征**（来自生产 agentic RL 训练轨迹）：

| 指标 | 数值 |
|---|---|
| 平均交互轮数 | **157 轮** |
| 平均上下文长度 | **32.7k token** |
| 每轮平均新增 token | **429** |
| KV Cache 命中率 | **98.7%** |
| DeepSeek-V3.2 的 cache-compute ratio | 约 **22 GB/PFLOP** |

含义：每一轮 Prefill 只需要为 429 个新 token 做计算，却要从存储加载 32.7k token 对应的 KV Cache。所以瓶颈不是 FLOPS，而是 KV 读取 I/O。

**硬件趋势**：从 NVIDIA Ampere 到 Blackwell，GPU FLOPS 的增长远快于 NIC 带宽和 HBM 容量，论文给出的 I/O-compute ratio 下降约 **14.4×**。NIC 带宽和 HBM 容量成为 agentic 推理的墙。

**架构层面的不对称**：

- 现代 AI 数据中心每台 GPU 配一个 400 Gbps 的 **compute NIC（CNIC / 东西向 NIC）**，每节点另有一个最多 400 Gbps 的 **storage NIC（SNIC / 南北向 NIC）**，两者物理隔离。
- 在 PD 分离架构中，命中 token 的 KV 默认只由 **Prefill Engine（PE）** 从远端存储加载。于是 PE 的 S-NIC 成为全系统吞吐瓶颈，而 **Decode Engine（DE）的 S-NIC 大量空闲**。
- 计算网总带宽远大于存储网，但计算网的流量是“亚毫秒级突发”的集合通信，存在间歇性空闲。论文的出发点就是：**把 DE 的空闲存储 NIC 和计算网的间歇空闲带宽都用起来**。

## 6.2 核心思想：双路径 KV 加载

两条路径：

1. **传统路径**：`storage → PE host DRAM → PE HBM`。
2. **新路径（DualPath）**：`storage → DE host DRAM → RDMA over compute network → PE HBM`。

关键点：

- 读哪条路径由全局调度器按 PE / DE 的读取队列和负载动态选择，把存储读流量分摊到所有节点的 S-NIC 上。
- DE 读到的 KV 按 **layer** 流式传给 PE，与 layer-wise prefill 的计算重叠；DE 的 host DRAM 充当缓冲，不需要在 GPU HBM 中同时放下整个上下文。
- 论文强调该数据路径“inherently avoids network congestion”：它不把 KV 塞进存储网热点，也不与延迟敏感的模型通信抢高优先级带宽，而是走计算网的低优先级流量。

## 6.3 关键机制

### (1) 两种 block 布局：FullBlock 与 LayerBlock

- **FullBlock**：包含所有层的 KV；**所有与存储的交互都用 FullBlock**。
- **LayerBlock**：只包含单层 KV；**PE 加载到 HBM、PE→DE buffer、DE→PE HBM 的传输都用 LayerBlock**，以匹配 layer-wise prefill 的逐层执行。

原因：layer-wise prefill 为了绕过 HBM 容量限制，每次只保留一层 KV，把有效 batch 放大“层数”倍；但这也把 KV 切成大量细粒度块，要求存储 → host DRAM → HBM 的传输开销足够小，并能和计算重叠。

### (2) CNIC-centric 的 H2D/D2H 数据路径

- 传统 GPU 数据搬运用 GPUDirect 或 CUDA copy engine，走 PCIe，无法和延迟敏感的集合通信隔离。
- DualPath 让 **GPU 的所有 H2D/D2H 都经过与 GPU 配对的 CNIC**：
  - 加载：先从存储读到 host DRAM，再向 GPU 配对的 CNIC 提交 **RDMA Write** 请求，完成本地 H2D 拷贝。
  - 写回：先经 CNIC 把新生成的 KV 搬到 host DRAM，再走存储网持久化。
- 这样 **CNIC 成为 GPU PCIe 流量的中心 QoS 调度点**，可以用同一套计算网 QoS 机制统一隔离 KV 流量和模型推理集合通信。

### (3) 流量隔离：VL / TC + WRR

- **InfiniBand**：
  - 所有模型推理通信映射到专用高优先级 **VL**；
  - 所有其他流量（含 KV Cache 传输）映射到单独的低优先级 VL；
  - 交换机与 NIC 的 VL arbiter 配成 **加权轮询（WRR）**，约 **99%** 带宽留给高优先级 VL，剩余约 **1%** 给低优先级 VL 防止饿死。
  - 附录 A.1 的具体配置：`qos_high_limit=240`、`qos_vlarb_high=0:192,1:192,2:0,3:192`、`qos_vlarb_low=0:192,1:192,2:64,3:192`（第 2 个 VL 是低优先级 KV 流量）。
- **RoCE**：用 DSCP → Traffic Class 映射，配置 4 个无损 RDMA TC 并启用 **PFC**，用比例调度权重把大部分带宽留给推理流量、小部分留给 KV 流量。
- 效果：模型执行流量几乎不受 KV 传输影响，同时 KV 流量可以“机会式”利用计算网的空闲带宽。

### (4) 请求调度：Engine 间 + Engine 内

- **Inter-Engine Scheduling**：
  - 每个 engine 上报 `(读队列长度, 当前 token 负载)`；
  - 请求按读取队列长度和 token 数分类，优先把请求分给读取队列短的 PE / DE；
  - 选读取侧时，比较 PE 与 DE 哪边磁盘读队列更短；论文明确说当前是“一个请求选一条路径”，把同一请求拆到两条路径列为 future work。
- **Intra-Engine Scheduling**（只对 PE 做，DE 总是把所有请求放进 forward batch）：
  - 数据并行 attention 下，各 GPU 处理的请求不同会导致 attention 层执行时间不均衡，FFN 前需要同步，产生 GPU 气泡。
  - 用 **compute quota** 限制一个 forward batch 内 attention 层的预估执行时间；FIFO 加请求，超出 quota 就对新增 token 数做二分，必要时 chunked prefill。
  - 论文报告 attention 执行时间的 **max/avg 低至 1.06**。

## 6.4 理论分析：什么时候双路径不会引入新瓶颈

论文第 4.2 节在以下假设下做了带宽 / 内存压力分析：

- 每节点 **8 GPU**，每 GPU 一个 compute NIC，带宽为 `B`；
- 每节点一个 storage NIC，带宽 `B_s`（论文取 `B_s = 50 GB/s`，即 400 Gbps）；
- 每节点内存带宽 `M`（论文取 500 GB/s）；
- PCIe 拓扑良好、任务调度均衡、**计算网本身无拥塞**、存储读带宽被完全利用。

推导了 PE CNIC、DE CNIC、PE DRAM、DE DRAM 的压力约束，得到无瓶颈的 P/D 比例范围：

**1/7 ≤ P/D ≤ 7/2**（在 8 GPU/节点、存储带宽 50 GB/s、内存带宽 500 GB/s 的假设下）。

这覆盖了大多数实际配置。注意这个结论的关键前提是“计算网无拥塞”和“调度均衡”——DualPath 的拥塞管理主要是**避免制造拥塞 + QoS 隔离**，不是处理已经发生的计算网拥塞。

## 6.5 实验设置与关键数字

**测试床**：

- 每台服务器 8 张 NVIDIA Hopper GPU、双路 CPU；
- 每节点 **8 个 400 Gbps RDMA NIC** 组成 InfiniBand 计算网，另加 **1 个 storage NIC** 接 3FS；
- 计算网与存储网物理隔离；
- 集群级 3FS **没有内部 DRAM cache**，可以打满 storage NIC 的 400 Gbps。

**模型**：DeepSeek-V3.2（DS660B）、27B 缩小的 DS27B、Qwen32B。

**数据集**：三组生产 agentic RL 轨迹，MaxLen 32K / 48K / 64K，每组 500 条轨迹；表 2 统计各数据集的 turns / append / gen / total context 分布（正文给出的均值是 157 轮、429 append、32.7k context）。

**主要结果**：

- 离线推理吞吐最高 **1.87×**；
- 在线服务平均吞吐 **1.96×**，不违反 SLO；
- APS 容量：DS27B **1.67×**，DS660B **2.25×**；
- 消融（相对 Basic 的 JCT 降低）：
  - 仅 layer-wise prefill：**−17.21%**；
  - 加双路径：**−38.19%**；
  - 再加调度：**−45.62%**；
- 存储 NIC 负载 max/avg 从 **1.53** 降到 **1.18**；attention 执行时间 max/avg 低至 **1.06**；
- 大规模：离线 2P4D（2K agents）→ 48P96D（48K agents），JCT 3,167 s vs 3,201 s，近线性扩展；在线 2P4D 0.4 APS → 44P88D 8.8 APS，吞吐 **22×** 且延迟相近；scheduler CPU 占用 < 10 核；
- 实现：在自研推理框架上约 **5K 行**修改。

## 6.6 与存储网络 / 拥塞控制的关系

**它真正改变的是“存储带宽的拓扑观”**：

- 存储网络带宽不是一个全局池，而是**按 engine 类型不对称分布**的。Prefill 密集读 KV 时，PE 的 S-NIC 饱和而 DE 的 S-NIC 空闲。DualPath 把“存储读”从 PE 卸载到 DE，再用计算网把数据搬回 PE，相当于给存储网络加了一条**经过计算网的旁路**。
- 这条旁路的代价是：占用 DE 的 host DRAM、占用 DE 的 CNIC 和计算网带宽、引入额外的 H2D/D2H 和 layer 级流水。所以它必须配合 QoS 隔离，否则会伤害延迟敏感的推理集合通信。

**它的“拥塞控制”是什么**：

- 不是 DCQCN / Timely 之类的端到端 CC，而是：
  1. **调度层负载均衡**：按 S-NIC 读队列选路径，避免把读压力堆在 PE；
  2. **网络层 QoS 隔离**：IB VL + WRR 99% / 1%，RoCE TC + PFC；
  3. **数据路径设计**：layer 级流式传输 + 计算重叠，降低突发；
  4. **理论 P/D 比例约束**：从容量规划上避免 CNIC / DRAM 成为瓶颈。

**对存储网络研究的启发**：

- 存储网络 CC 可以把“计算网的空闲带宽”当成弹性容量，但需要解决跨 fabric 的端到端拥塞信号、优先级反转、PFC 死锁和公平性问题。
- 论文把“同一请求拆到两条路径”列为 future work——这其实是一个很好的研究点：如何按 chunk / layer 粒度把 KV 读拆分到 PE 和 DE，并做联合调度与拥塞控制。
- 对存储系统（3FS）而言，DualPath 把读请求的来源从 PE 扩展到 DE，等于让存储集群面对更多、更分散的客户端；这会影响存储侧的 grant / 并发控制策略。

## 6.7 局限与开放问题

1. **假设计算网无拥塞**：理论分析和实验都假设计算网有足够空闲带宽。若计算网本身已高负载，低优先级 KV 流量会被挤压，DualPath 的收益会下降。
2. **QoS 依赖硬件**：IB VL / RoCE TC + PFC 的配置需要全网交换机、NIC 一致支持；PFC 的 head-of-line 和背压扩散风险没有展开讨论。
3. **单请求不拆分**：当前一个请求只选一条路径，没有把同一请求的 KV 读取分到两条路径；作者列为 future work。
4. **P/D 比例需要调参**：无瓶颈区间虽宽，但实际最优 P/D 比例仍需大量实验；论文自己说大规模实验没有展示出比“多个小规模单元”更好的 JCT / 容量，主要价值在减少碎片化和调度灵活性。
5. **额外开销**：DE host DRAM 缓冲、CNIC 上的 H2D/D2H、layer 级细粒度传输都带来额外延迟和复杂度；论文的 5K 行修改也说明工程门槛不低。
6. **工作集分析**：论文第 8.2 节指出，真实 agent 的工具调用间隔会拉长 JCT，使 KV 工作集按 A² 扩张、存储成本按 A³ 增长；当前实验假设零工具调用延迟，真实工作集可能更大、命中率更低。
7. **多租户与安全**：没有讨论多租户下的 QoS 隔离、KV 数据隔离和存储网 / 计算网联合调度。

---

# 7. 3FS 精读

> 论文：*Deployed System: 3FS: A High-Bandwidth Distributed File System for AI Infrastructure*（2026，Deployed System 版）
> 代码：https://github.com/deepseek-ai/3FS
> 注意：Fire-Flyer AI-HPC 为 SC'24 论文；3FS 部署系统论文的正式 venue 尚未核实，引用时请以 PDF / 仓库为准。

## 7.1 为什么 DeepSeek 要自研 3FS

论文给出三个生产负载：

1. **数据预处理**：训练需要 32 万亿 token，原始网页是数千亿 HTML；Smallpond 等流水线反复读写 PiB 级中间结果。要求高顺序读写带宽。
2. **模型 checkpoint**：DeepSeek-V4-Pro 单次 checkpoint 约 **10 TiB**（参数 + FP32 optimizer state），每 **5–20 分钟**写一次；后训练 / 评测任务会并发加载不同 checkpoint，产生几十路并发读写。
3. **KV Cache 存储**：推理上下文最长到 1M token；KV block 复用间隔长尾，chatbot 的 P99 > **12 小时**。需要约 **100 PiB** 级 SSD 才能把命中率维持在 95% 以上；并且需要高随机读写带宽（KV block 粒度）。

三个设计目标：**高带宽、一致性、兼容性**（x86/ARM、不同内核版本的 FUSE 客户端）。

## 7.2 架构与数据路径

3FS 由三类组件构成：

```
Client (FUSE + USRBIO 共享内存)
   ├── metadata ops ──→ Metadata Service ──→ FoundationDB
   └── data ops ──────→ Chunk Servers (RDMA RPC, Direct I/O)
                         ├── 本地 SSD 上的 chunk 文件
                         ├── RocksDB 存 chunk 元数据 / 分配 bitmap
                         └── chain replication / EC
```

**客户端**：用户态 FUSE 文件系统。元数据操作和普通数据访问走 FUSE；性能关键 I/O 走数据解耦的共享内存接口。

**元数据服务**：无状态服务 + FoundationDB（SSI 事务）。元数据对象分 inode 和 dentry；inode 值里包含 chunk size、chain table 选择范围和 shuffle seed，客户端可本地计算 chunk 位置，不必每次访问元数据。

**Chunk Server**：文件切成固定 chunk（64 KiB–64 MiB，默认 512 KiB），每个 chunk 复制或 EC 到多个节点（一条 **chain**）。每个 chunk server 在每块 SSD 上建本地文件系统（如 XFS），chunk 数据放在预分配大文件里，chunk 元数据放 RocksDB；数据读写全部 **Direct I/O**，不用 page cache 或自管理数据缓存；chunk 更新用 **copy-on-write**，RocksDB 元数据原子更新作为提交点。

**读写路径**：

- 读：客户端发 RDMA RPC 到 chunk server → chunk server 用 Direct I/O 从本地 SSD 读 → 用 **RDMA WRITE** 写回客户端。
- 写：chunk server 用 **RDMA READ** 从客户端拉数据 → 写本地 SSD（CoW）→ 沿 chain 传播。

## 7.3 关键设计

### (1) 数据解耦的 FUSE 客户端（USRBIO）

**FUSE 为什么不够**：

- 并发有限：基准里 FUSE 峰值约 **400K IOPS**；4 KiB 读只有约 **1.6 GiB/s**，远低于 200 Gbps RNIC；
- 额外内存拷贝：应用 ↔ 内核 ↔ 用户态 daemon。

**3FS 的做法**：

- 元数据、通用数据访问、资源回收仍走 FUSE，保留 POSIX 兼容；
- 性能关键 I/O 走共享内存接口：应用与用户态 daemon 共享 `Iov`（数据 buffer，直接注册给 RDMA NIC）和 `Ior`（提交 / 完成队列），按 `io_uring` 风格的 submission-completion 模型执行，绕过 FUSE 内核路径和一次拷贝；
- 用 `<mountpoint>/3fs-virt/iovs` 目录 fd 作为进程级 lease；应用崩溃时 FUSE 发 `FUSE_RELEASEDIR` 通知，daemon 回收 Iov / Ior，in-flight 操作保持引用直到完成。

### (2) 面向 AI 负载的元数据优化

FoundationDB 事务吞吐有限，而数据路径上的 `open`、文件 size 更新都会触发事务。3FS 的优化：

- **只读 open 不持久化文件描述符**：减少无谓的元数据写；
- **size / mtime 批量上报**：客户端本地记录最大写位置和最新 mtime，默认每 **5 秒**上报，元数据服务合并；需要精确值时（`fsync` / `close`）再向 chunk server 查询最后一个本地 chunk 重建；
- **同一 inode 的更新用 rendezvous hashing 路由到固定元数据服务**，合并 / 串行化后再提交，减少 FoundationDB 事务冲突。

### (3) BIBD 数据放置

- 每个 chunk 的副本 / EC stripe 组成一条 **chain**；所有 chain 构成 **chain table**。
- 要求：每个节点出现在相同数量的 chain 中（正常时负载均衡）；每对节点共同出现在相同数量的 chain 中（单节点故障后流量均匀迁移）。
- 这就是 **Balanced Incomplete Block Design（BIBD）**。chain table 离线预计算，文件伪随机选择 chain；客户端本地计算位置，不用查元数据。
- BIBD 同时适用于 replication 和 EC（每条 chain 是一个 stripe）。
- 论文表 4 给出 7 节点、3 副本的 BIBD chain table 示例：每个节点出现在 3 条 chain 中，每对节点恰好共同出现 1 次。

### (4) CRAQ 读任意副本 + copy-on-write

- 链复制写：写到 head，沿链传播，到 tail 提交，提交信号回传。
- **CRAQ 读任意副本**：每个副本保留已提交版本和 pending 版本，读可走任意副本，从而聚合所有副本读带宽。
- 3FS 的简化：
  1. 每个 chunk 最多一个 pending 版本；
  2. 用 chunk server 的 copy-on-write 保留已提交版本，省掉 WAL。
- 读路径：若没有 pending 版本，副本直接返回已提交版本；若有，原版 CRAQ 会去问 tail，3FS 改为让客户端稍后重试（或允许 relaxed consistency 的应用显式读 pending 版本），从读路径中去掉一次 tail 请求。

### (5) Best-effort EC

- 初始只有 replication；数据量增长后空间开销太大，引入 EC（如 8+2、4+2；KV 用 10+2 / 4+2）。
- 每个满 chunk 独立、best-effort 转 EC：只有已满且一段时间（如 30 分钟）未改写的 chunk 才转；部分满或频繁改写的 chunk 保持 replication。
- 部分更新：EC 的部分更新要跨多个 chunk server 原子更新数据和 parity，引入分布式事务；3FS 直接先转回复制再更新。
- EC 读：客户端先访问 replication chain 里的一个 chunk server；若已转 EC，只返回元数据，客户端再去 EC chain 读 k 个数据块 + 1 个 parity；为降低延迟可以并行读 k+1 块，取最先到的 k 块。
- 转换状态原子地记录在 chunk 元数据里。

### (6) 故障恢复

- 链恢复在每条 chain 内串行：同一时间只有一个节点同步，前驱追上后再下一个；不同 chain 并行。
- EC 恢复由 chunk server 驱动：读可用数据和 parity，重建缺失块并写本地。
- 客户端在降级读时可能触发重建并写回；每个客户端贡献的恢复 IOPS 被限速，避免压垮 chunk server。
- **KV Cache 的特殊策略**：不做主动 EC 恢复；客户端只在降级读时**概率性**恢复。原因：减少恢复写流量对前台请求的干扰；KV 丢失不影响正确性；热 KV 会被反复读自然恢复，冷 KV 可以保持降级直到被淘汰。

### (7) KV Cache 在 3FS 上的组织

- 两类 KV：**CSA/HCA**（每 4 / 128 token 压成一个 KV 向量）和 **SWA**（最近 128 token 的 KV）。
- 把各层 CSA/HCA 按 128 token 组成一个 KV block：V4-Flash 约 **440 KiB**，V4-Pro 约 **630 KiB**；SWA + 未压缩 CSA tail 组成一个 block：V4-Flash 约 **5.64 MiB**，V4-Pro 约 **8.59 MiB**。
- 每个 KV block 作为 3FS 的一个 chunk 存储，key 是前缀 hash + KV 类型；复用 chunk server 上的 RocksDB 建索引（chainID + 128-bit prefix hash → 本地文件偏移），value 加 2 字节类型前缀区分 KV chunk 和普通文件 chunk，共用分配器和批量读写 RPC。
- 淘汰：LRU；淘汰时删除 RocksDB entry，并用 `fallocate(FALLOC_FL_PUNCH_HOLE)` 在本地文件打洞。**不显式执行 TTL**。
- 容错：V4 用 10+2 EC，V4.1-Flash 用 4+2 EC，保证数据 / parity block > 32 KiB，对 SSD I/O 友好。

## 7.4 生产部署与关键数字

**硬件与集群**（通用实例）：

- 240 个存储节点；
- 每节点：1 × 96-core AMD EPYC 9A85，12 × 96 GB DDR5-6400，20 × 30.72 TB PCIe 5.0 ×4 SSD，2 × Mellanox ConnectX-7 400 Gbps；
- 网络用 **RoCE** 降低成本；两副本下约 **64 PiB** 可用容量；
- 3 个元数据服务节点（同时跑 FoundationDB 和 cluster manager）；
- 全集群 18 个 3FS 实例，总数据约 **1 EiB**。

**KV 专用实例**：

- 300 个存储节点，约 **100 PiB** KV Cache；
- 读：平均 **6.3 TiB/s**，峰值 **10.8 TiB/s**；
- 写：平均 **530 GiB/s**，峰值 **858 GiB/s**；
- 每个 LLM 请求读齐所需 KV 的中位延迟 **14.7 ms**；
- 日级命中率：V4-Flash 最低 **94.1%**，V4-Pro 最低 **96.2%**；
- 周级：V4-Flash 最低 92.0%、平均约 95.0%；V4-Pro 最低 96.3%、平均 97.6%；
- 观测到的 TTL 下界：API 至少 **2.7 天**，chatbot 至少 **7.7 天**；
- 上下文长度分布（表 1）：V4F-API P50 14.3K / P90 165K / P99 483K / Max 1M；V4P-API P50 54.3K / P90 261K / P99 507K / Max 1M；V4F-Chat P50 9.5K / P90 157K / P99 632K / Max 972K。

**数据预处理 GraySort**：

- 110.5 TiB 数据、3 阶段、8,192 分区、50 个计算节点（每节点 192 核、2.2 TiB DRAM、1 × 200 Gbps NIC）；
- 端到端 **30 分 14 秒**，**3.66 TiB/min**；
- 3FS 峰值读 **1105.3 GiB/s**、写 **230.05 GiB/s**；两副本下服务端聚合写流量 **460.1 GiB/s**。

**HDD 集群**（第 7 节讨论）：

- 最大 HDD 集群存约 **500 PiB** 网页 / 备份数据；
- chunk 从 SSD 集群的 100 KiB 级增大到 HDD 集群的 10 MiB 级，避免大顺序 I/O 被切成过小的 chunk；
- HDD 故障更频繁（约每周 5 块盘），用 3 副本 + 8+3 EC。

## 7.5 与存储网络 / 拥塞控制的关系

**3FS 的拥塞控制是“应用层 receiver-driven credit + 布局 + 恢复策略”**，不是 DCQCN / PFC 这类网络层 CC：

1. **读方向：RDMA WRITE + 客户端 grant**
   - chunk server 发起 RDMA WRITE，好处是 server 侧 buffer 在 RDMA 完成后即可回收，不用等客户端（客户端可能挂）。
   - 多个 chunk server 同时向同一客户端写会造成 **client-side incast**。
   - 客户端在发出写之前要拿 grant，限制每个客户端并发 **in-flight receive 请求数为 32**。
   - 论文承认这会增加端到端 I/O 延迟，但对维持集群可持续高带宽是必要的；并指出这与工业界（如 3FS 引用的某生产系统）的 congestion control 观察一致。
2. **写方向：RDMA READ + 每 chunk server 并发限制**
   - chunk server 主动从客户端拉数据，便于 server 控制并发；限制每个 chunk server 的 in-flight RDMA read 数。
3. **Batched I/O vs Pipeline I/O**
   - 3FS 显式优化 **batched I/O**：把对同一 chunk server 的多个读请求聚成一个 RPC，只占一个 inbound slot，因此 32 个 in-flight 限制对 batched I/O 友好；
   - **pipeline I/O** 每个读请求独立一个 RPC，各自占一个 slot，对这个固定 32 阈值不友好。
4. **布局与恢复也是流控的一部分**
   - BIBD 让正常时和单节点故障后的流量都均匀分布，避免“故障后热点”；
   - 链内串行恢复限制恢复流量；
   - EC 恢复和客户端降级读限速；
   - KV 的概率性恢复 / 不主动恢复避免恢复写干扰前台。
5. **KV 索引复用 chunk 分配和批量 RPC**：KV chunk 与普通 chunk 共享 bitmap allocator 和 batched read/write RPC，降低系统复杂度，也让 KV 流量享受同一套 grant 流控。

**对存储网络研究的启发**：

- 存储网络的拥塞往往表现为 **接收端 incast、EC 恢复流量、元数据事务、副本链尾延迟**，不是单纯的交换机队列问题。
- 固定 32 的 grant 阈值很粗：它不区分 chunk 大小、网络 RTT、多租户优先级、读写混合；pipeline I/O 场景下会成为瓶颈。这正是一个可以做的题：**自适应 grant / credit、按请求大小和 SLO 加权的接收端流控、与 DCQCN/PFC 的协同**。
- 3FS 的“不主动恢复 KV、客户端概率性恢复”是一个很好的“恢复流量与前台流量隔离”设计，但缺少理论上的最优概率和速率控制。
- 元数据仍然依赖 FoundationDB 全局事务；论文自己说按 per-user subtree 分区优化留作 future work——元数据面的扩展性、热点和尾延迟仍是开放问题。

## 7.6 局限与开放问题

1. **固定 32 in-flight**：粗粒度、静态，对 pipeline I/O 不友好；没有自适应网络 RTT / 带宽 / 请求大小。
2. **没有端到端网络 CC**：依赖 receiver grant 和 RDMA 的 lossless / RoCE 配置；PFC 配置、ECN、DCQCN 的交互没有展开。若存储网本身出现交换机拥塞，3FS 的 credit 只能控制接收端 incast，不能解决全网公平性。
3. **EC 部分更新**：部分更新要转回复制，带来写放大和状态转换开销；转换是 best-effort，可能长期停留在复制状态。
4. **元数据**：全局 FoundationDB，事务冲突和扩展性有限；论文把 per-user subtree 分区列为 future work。
5. **KV 没有显式 TTL**：完全靠 LRU 淘汰；不同模型 / 租户的缓存价值、SLO、成本没有区分。
6. **固定 EC 配置**：V4 10+2、V4.1-Flash 4+2；没有按热度 / 生命周期动态调整。
7. **多租户 QoS 缺失**：没有按租户 / 作业的带宽配额、优先级、隔离策略；生产上靠多实例拆分（KV 专用实例、通用实例、HDD 实例）缓解。
8. **论文主要是生产观测**：没有和 CephFS / Lustre 等系统做同条件对比，更多是“大规模部署 + 长时运行”的系统论文；可复现性依赖开源代码和真实负载。
9. **部署论文 venue 未核实**：引用时注意与 SC'24 的 Fire-Flyer AI-HPC 区分。

---

# 8. 对存储网络选题的启示

| 方向 | 已有工作 | 可做的题 |
|---|---|---|
| 接收端流控 / incast | 3FS 固定 32 grant | 自适应 credit、按 chunk 大小 / RTT / SLO 加权、与 DCQCN/PFC 协同 |
| 跨 fabric 存储路径 | DualPath（storage→decode→compute→prefill） | 同一请求拆分到双路径、跨存储 / 计算网的联合 CC、优先级反转与 PFC 死锁避免 |
| 存储层全局流量工程 | AITURBO grouped I/O + 去重 + 规划 | 在线计划更新、异构拓扑、与反应式 CC 的对比 / 融合 |
| KV 流量调度 | Mooncake Conductor、DualPath 调度 | SLO 感知的 KV 预取 / 淘汰 / 副本 / 路径选择联合优化 |
| Checkpoint 流量 | Checkmate 网络内多播、AITURBO、3FS | 多租户 shadow 资源分配、PFC 背压隔离、网络内复制与存储写回的权衡 |
| 恢复流量隔离 | 3FS EC 恢复限速、KV 概率性恢复 | 恢复速率的最优控制、前台 SLO 约束下的恢复调度 |
| 元数据面 | 3FS FoundationDB、FalconFS 无状态服务端 | 元数据热点、事务冲突、跨租户分区与尾延迟 |

---

# 9. 链接与开源汇总

| 论文 | 会议 / 版本 | 链接 | 开源 |
|---|---|---|---|
| Mooncake | FAST 2025（Best Paper） | https://www.usenix.org/conference/fast25/presentation/qin ；https://arxiv.org/abs/2407.00079 | https://github.com/kvcache-ai/Mooncake |
| DualPath | SIGCOMM 2026；arXiv:2602.21548 | https://conferences.sigcomm.org/sigcomm/2026/program/papers/ ；https://arxiv.org/pdf/2602.21548 | 未见 / 未核实 |
| AITURBO | FAST 2026 | https://www.usenix.org/conference/fast26/presentation/hao | 未见（华为生产系统） |
| Checkmate | NSDI 2026 | NSDI'26 program | https://github.com/hipersys-team/checkmate |
| 3FS | Deployed System 论文（2026）；Fire-Flyer AI-HPC 为 SC'24 | 3FS 仓库文档 / PDF | https://github.com/deepseek-ai/3FS |
| FalconFS | NSDI 2026 | NSDI'26 program | https://github.com/falcon-infra/falconfs |

> 注：AITURBO 的论文页面和 PDF 中未找到公开代码仓库；3FS 的部署系统论文正式发表信息待核实，本文按“Deployed System 版 2026 论文”引用。
