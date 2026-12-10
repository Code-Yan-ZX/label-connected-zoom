# 当前研究入口

仓库：`label-connected-zoom`（路线 B · 方法论文）
同级：[`vlm-low-budget-audit`](https://github.com/Code-Yan-ZX/vlm-low-budget-audit)（路线 A · 反共识实证/审计）

## 一句话

在 4K/8K 超高清、4K GUI 与多页密集文档上，主动放大模型会"读得清但绑错"；
LCZ 用**标签连带裁剪 + 显式视觉索引锚定 + Post-SFT/RL 对齐**修掉绑定，而不是修清晰度。

## 现在在哪

| 阶段 | 状态 |
| --- | --- |
| 0 尺度前提验证 | **部分完成（2026-12-10）**：4K GUI 相变实测——整图通道 2048 token 后进入平台期（47.5%→50.3%，壁钟 1,388→2,492 ms），256-token 全局 + 已知框局部补清在请求 512 token 时已达 95.2%（748 ms）；结论限定在 oracle 定位层，自动定位仍未解决。证据：[`results/canonical_tables/screenspot_resolution_phase.csv`](../results/canonical_tables/screenspot_resolution_phase.csv) |
| 1 失败模式刻画 | 未开始（素材依赖阶段 0 的底座与评测口径） |
| 2 Label-Connected Crop | 未开始 |
| 3 Post-SFT / RL | 未开始 |
| 4 主表 | 未开始 |

本仓库自 2026-12-10 起拥有自有实验结果（跨底座锚点 + 4K 相变，见 `results/canonical_tables/`），
**本文件中只引用能追溯到 `results/` 具体文件的数字。** 动机侧数字来自路线 A，按其证据索引口径引用，见 [MOTIVATION.md](MOTIVATION.md)。

## 已迁入的分析材料（2026-12-10）

- 审计叙事（英文/中文）：[`docs/audit/audit_readme_en.md`](audit/audit_readme_en.md)、[`docs/audit/audit_readme_zh.md`](audit/audit_readme_zh.md)
- 七张 canonical 表 + 索引：[`results/canonical_tables/`](../results/canonical_tables/README.md)
- 四项论文图表：[`figures/`](../figures/README.md)（由 `scripts/plot_paper_figures.py` 从表内数字渲染）
- 实验管线与预注册：[`experiments/`](../experiments/)、[`scripts/`](../scripts/)
- 冻结评测栈：[`configs/qwen3vl8_audit_freeze.json`](../configs/qwen3vl8_audit_freeze.json)

## 阅读顺序

1. [MOTIVATION.md](MOTIVATION.md) —— 三个部件各自由哪个已观测失败模式逼出来。
2. [PLAN.md](PLAN.md) —— 阶段、消融矩阵、判据、止损条件。
3. [`docs/audit/audit_readme_en.md`](audit/audit_readme_en.md) —— 已迁入的审计叙事与三盲区结论。
4. 路线 A 的 `docs/EVIDENCE_ARCHIVE.md` —— 机制实验的原始账本。

## 立即要做的三件事

1. **阶段 0.1**：已有首批 4K GUI 证据（见上表，oracle 定位口径）。下一步做**自动定位前提下的净收益**（替换 oracle），以及 8K / 多页密集文档的尺度外推；自动定位失败仍是硬约束。
2. **锁定底座**：方法线的 DeepEyes / Q-Zoom 范式 checkpoint 与评测协议写进 `configs/` 冻结（审计与相变用的底座已冻结在 `configs/qwen3vl8_audit_freeze.json`）。
3. **写失败模式抽取脚本**：把"可读但绑错"从"看不清"里分离出来（阶段 1 的判据基础）。

## 口径约定

- 成本一律报**端到端真实墙钟**，视觉 token 数只作为次要指标。
- 结论区分：正式比较 / 事后择优上限（oracle）/ 已接触图诊断 / 接口失败 / 未执行计划。
- 每个实验先预注册再跑，协议改动写修正案，不改原文。
