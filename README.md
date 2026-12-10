# Label-Connected Zoom (LCZ)

面向高分辨率 VLM 的**局部补清 + 标签连带绑定**方法：在 4K/8K 超高清、4K GUI 与多页密集文档上，
让主动放大（Active Zoom / Thinking-with-Images）真正读对，而不只是读清楚。

本仓库是**路线 B（方法论文）**的工作区。2026-12-10 起，路线 A 的审计产物（canonical 表、
图表、跨底座锚点与 4K 相变实验）迁入本仓库：[`results/canonical_tables/`](results/canonical_tables/README.md)、
[`docs/audit/`](docs/audit/audit_readme_en.md)、[`figures/`](figures/README.md)、[`experiments/`](experiments/)；
机制侧原始账本仍在同级
[`vlm-low-budget-audit`](https://github.com/Code-Yan-ZX/vlm-low-budget-audit)（路线 A）。

## 问题：放大之后会"读错"，而不是"看不清"

在 1K 单图尺度上，整图原生降分辨率就是极强对照，局部补采买不回端到端成本——这是路线 A 的结论。
但一旦把战场换到 4K/8K、多页密集文档，整图通道预算根本装不下，局部补采成为唯一可行路径。
此时出现两类新的失败：

1. **局部显著性劫持（local saliency hijack）**：放大后的 crop 内，最显眼、最清晰、字号最大的字段
   压过了题面真正指向的字段，模型把答案给了"更好读的那个"。
2. **竞争字段串读（competing-field cross-read）**：局部补清把字段变成**可读**，但可读 ≠ **绑对**——
   相邻同类字段（表格列、图例、多行价格）在只给出 crop 的情况下失去了与标签的全局绑定关系。

路线 A 的第 4、5 章机制实验正好量化了这两点：Known-ROI 存在可观空间，但自动化死于低清定位悖论，
且补清之后出现字段串读。详见本仓库 [docs/MOTIVATION.md](docs/MOTIVATION.md)。

## 已迁入的尺度证据（2026-12-10）

- **4K GUI 相变（ScreenSpot-Pro，600 题冻结名册）**：整图升清 256→4,096 token 为 9.0%→50.3%，
  2048 之后进入平台期（+2.8 pp / +1,104 ms）；而 256-token 全局 + 已知框局部补清在请求
  512 token 即达 **95.2%（748 ms）**。这是 oracle 定位口径，自动定位仍未解决——正是
  Label-Connected Crop 与绑定对齐要补的缺口。表：
  [`results/canonical_tables/screenspot_resolution_phase.csv`](results/canonical_tables/screenspot_resolution_phase.csv)。
- **跨底座锚点（Qwen3-VL-8B 三域全量）**：题面触发 +18% 仍稳定胜原生 R-res
  （TextVQA +1.08 pp [+0.35, +1.80]，ChartQA +1.32 pp [+0.71, +1.97]）；
  encode-then-prune 复现"Text 升 / Chart 降"并付出 +13.5% 壁钟。表：
  [`results/canonical_tables/qwen3_three_domain_anchor.csv`](results/canonical_tables/qwen3_three_domain_anchor.csv)。
- 完整审计叙事与其余五张表见 [`docs/audit/audit_readme_en.md`](docs/audit/audit_readme_en.md)
  与 [`results/canonical_tables/README.md`](results/canonical_tables/README.md)。

## 方法（三个部件）

| 部件 | 解决什么 | 一句话 |
| --- | --- | --- |
| **Label-Connected Crop** | 竞争字段串读 | 裁剪单元不是"目标框"，而是"目标 + 其所属标签/表头/轴向的连接闭包"，把绑定关系随像素一起送进模型。 |
| **显式视觉索引锚定** | 局部显著性劫持 | 每个 crop 携带全局坐标与来源索引，回答时要求引用锚点而非自由描述，防止 crop 内显著性接管选择。 |
| **Post-SFT / RL 对齐** | 内生能力 | 用"可读但绑错"的对比对做监督与偏好优化，让模型内生出正确绑定能力，而不是靠外部提示词兜底。 |

## 战场

- 超高清：HR-Bench、V\* Bench
- 4K GUI：ScreenSpot-Pro
- 多页密集文档：长上下文文档 QA（多页、密表、图例）

## 目录

```
docs/            研究入口、动机、实验计划
scripts/         采集与评测脚本
configs/         运行配置（冻结协议参数）
experiments/     预注册与运行说明
results/         结构化结果（JSON/JSONL）
figures/         论文图表
```

## 状态

初始化。动机证据来自路线 A 的已完成实验；本仓库的主实验尚未开跑。
计划见 [docs/PLAN.md](docs/PLAN.md)，接手说明见 [AGENTS.md](AGENTS.md)。
