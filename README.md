# cc 调研讨论（AI 集群拥塞控制 / 流控 / 存储网络）

本仓库整理 2026-12 期间关于 **AI 集群拥塞控制、流控与存储网络** 的调研文档与讨论记录，共三条主线：

1. **顶会论文全景调研**：2022–2026 年网络 / 系统顶会中的 AI 集群拥塞控制与流控论文，去重后 **319 篇**，含分类、硬件 / 开源 / 协议修改三项属性标注。
2. **AI 存储网络专题**：聚焦推理 **KV Cache** 与训练 **Checkpoint**，给出约 50 篇推荐清单，并对最推荐的 5 篇（Mooncake、DualPath、AITURBO、Checkmate、3FS/FalconFS）做了逐篇解读，对 **DualPath** 和 **3FS** 做了逐项精读。
3. **PD 共池网络专题**：从 **Prefill/Decode 共池（非分离）** 视角整理网络、GPU fabric、池内 KV/前缀移动、路由与弹性扩缩论文：核心 14 篇、相邻/支撑 7 篇、边界对照 6 篇（PD 分离论文仅作边界对照）。

## 文档导航

| 文件 | 内容 |
|---|---|
| [`docs/AI集群拥塞与流控_完整调研报告.md`](docs/AI集群拥塞与流控_完整调研报告.md) | 单文件完整版（659 行，319 篇去重论文，含 7 个部分）：调研口径、研究脉络、Top 25、分类清单、开源汇总等 |
| [`docs/AI集群拥塞与流控_分类标注版.md`](docs/AI集群拥塞与流控_分类标注版.md) | 319 篇论文的分类标注版（10 个主类 + 3 个补充类；硬件支持 / 开源代码 / 修改协议） |
| [`docs/AI集群拥塞与流控_顶会论文调研.md`](docs/AI集群拥塞与流控_顶会论文调研.md) | 最早的原始清单版（约 520 行、400+ 条论文条目） |
| [`docs/AI集群存储网络_推荐论文.md`](docs/AI集群存储网络_推荐论文.md) | 存储网络推荐清单（约 50 篇，含分类、选读路线、开源汇总、Top 5） |
| [`docs/AI存储网络_五篇推荐解读与精读.md`](docs/AI存储网络_五篇推荐解读与精读.md) | 五篇推荐论文解读 + **DualPath 精读** + **3FS 精读** + 选题启示 |
| [`docs/AI集群_PD共池网络问题论文.md`](docs/AI集群_PD共池网络问题论文.md) | **PD 共池（非分离）网络问题**专门文档（600 行）：定义与问题地图、Top 5、核心 14 篇总表与卡片、相邻 7 篇、PD 分离边界对照 6 篇、预印本注记、精读、选读路线、开源汇总 |
| [`discussions/讨论记录_AI集群拥塞流控与存储网络.md`](discussions/讨论记录_AI集群拥塞流控与存储网络.md) | 从 OpenCode 会话导出的完整 Q&A 讨论记录（用户提问 + 助手最终回复） |

## 推荐阅读顺序

**如果只读 5 篇（存储网络视角）**：

> Mooncake → DualPath → AITURBO → Checkmate → 3FS/FalconFS

五篇串成一条链：

**存储底座（3FS / FalconFS）→ 存储层借用计算网（AITURBO）→ KV 全局池化（Mooncake）→ KV 双路径跨网（DualPath）→ Checkpoint 网络内复制（Checkmate）**

**精读顺序建议**：3FS（生产存储底座、incast / grant）→ Mooncake（KV 池化与 Transfer Engine）→ DualPath（跨 fabric 双路径与隔离）→ AITURBO（存储层 grouped I/O 与规划）→ Checkmate（网络内 checkpoint）。

**如果只读 5 篇（PD 共池视角）**：

> EcoServe → Libra → Llumnix → GPUWeaver → Connex

**PD 共池主线**：避免传输（EcoServe / Bullet / Sarathi-Serve / FastPP）→ 管理传输（Libra / Llumnix / LoongServe / Preble / LMetric\* / Connex）→ 管理共享 fabric（GPUWeaver / TurboBus / Turbo / TokenWeave / MSCCL++ / fabric-lib）。

## 重要口径与勘误

- **论文属性口径**（主报告）：
  - 硬件支持：`否` 纯软件 / `可选` 依赖或受益于现有商用硬件 / `是` 必须新硬件；
  - 开源代码：`有` / `未见` / `未核实`；
  - 修改协议：`否` / `部分` / `是`。
- **推荐清单 Top 5 的第 5 行是 3FS / FalconFS 两个互补系统**：3FS 强在数据面带宽（checkpoint / KV 大块读写），FalconFS 强在元数据面与小文件随机遍历。解读以 3FS 为主讲，FalconFS 作为补充。
- **3FS 论文 venue**：本仓库所据为 2026 年 *Deployed System: 3FS: A High-Bandwidth Distributed File System for AI Infrastructure* 版本；截至整理时未在 FAST'26 / NSDI'26 / ATC'25 / OSDI'25 program 中核实到该标题。**SC'24 对应的是 Fire-Flyer AI-HPC 论文**，不是这篇部署系统论文。引用时请以 3FS 仓库与论文 PDF 为准。
- **DualPath**：SIGCOMM 2026；精读所据正文为 arXiv:2602.21548，标题 *DualPath: Breaking the Storage Bandwidth Bottleneck in Agentic LLM Inference*；SIGCOMM program 中的标题为 *DualPath: Accelerating Agentic LLM Inference by Harvesting Disaggregated KV-Cache Storage I/O*。
- **PD 共池文档边界**：`AI集群_PD共池网络问题论文.md` 以“PD 共池（统一 GPU 池，P/D 非长期专用分离）”为主线；Mooncake、DualPath、DistServe、Splitwise、KVServe、ARK 等 PD 分离论文只放在“边界对照 6 篇”，不计入核心 14 篇。核心 14 篇均发表于 2022–2026（含 Workshop），预印本单独标注。
- **PD 共池文档 venue 勘误**：
  - **ARK** 为 NAIC 2026（SIGCOMM Workshop），ACM DOI `10.1145/3789240.3828750` 虽归入 SIGCOMM 2026 proceedings（workshop 卷），**不是 SIGCOMM 主会**；
  - **GPUWeaver** 为 APSys 2026 Workshop，不是主会；
  - **Unison**（arXiv:2612.16457）、**Semi-PD**（arXiv:2504.19867）、**NetKV**（arXiv:2606.03910）、**DynaServe**（arXiv:2504.09285）为预印本，未核实顶会 venue；
  - **SMetric** 为 NSDI 2027，超出 2022–2026 范围，仅作补充注记。
- **PD 共池文档开源勘误**：
  - **Libra** 截至整理时无公开代码，论文仅称“will open source in the near future”；
  - **TurboBus / GPUWeaver / ARK** 未见公开代码；**FlexPipe** 仅见数据 trace 开源；
  - **Strata** 以 SGLang 集成为公开形态，无独立仓库；
  - **SkyWalker** 有 Zenodo artifact（`10.5281/zenodo.17155984`），独立官方 GitHub 未核实；`fzwark/KVRouting` 不是 SkyWalker 代码；
  - **Bullet** 官方仓库是 `github.com/zejia-lin/Bullet`（不是 `BulletServe`），ACM 题名为 *Bullet: Boosting GPU Utilization for LLM Serving via Dynamic Spatial-Temporal Orchestration*。
- 讨论记录按时间顺序导出，助手回复中的标题已降级；原始会话中的本地路径对应本仓库 `docs/` 下文件。

## 链接与开源汇总

| 论文 | 会议 / 版本 | 链接 | 开源 |
|---|---|---|---|
| Mooncake | FAST 2025（Best Paper） | https://www.usenix.org/conference/fast25/presentation/qin ；https://arxiv.org/abs/2407.00079 | https://github.com/kvcache-ai/Mooncake |
| DualPath | SIGCOMM 2026；arXiv:2602.21548 | https://conferences.sigcomm.org/sigcomm/2026/program/papers/ ；https://arxiv.org/pdf/2602.21548 | 未见 / 未核实 |
| AITURBO | FAST 2026 | https://www.usenix.org/conference/fast26/presentation/hao | 未见（华为生产系统） |
| Checkmate | NSDI 2026 | NSDI'26 program | https://github.com/hipersys-team/checkmate |
| 3FS | Deployed System 论文（2026）；Fire-Flyer AI-HPC 为 SC'24 | 3FS 仓库 / 论文 PDF | https://github.com/deepseek-ai/3FS |
| FalconFS | NSDI 2026 | NSDI'26 program | https://github.com/falcon-infra/falconfs |

## 远程仓库

- GitHub：`git@github.com:dongsanche/cc-.git`（https://github.com/dongsanche/cc-）

## 导出说明

- 讨论记录由 OpenCode 本地会话数据库导出，仅保留用户提问与助手最终回复，省略工具调用与过程性短消息。
- 原始完整调研文档保留在本地 `/home/cc/`，本仓库 `docs/` 下为同步副本。
