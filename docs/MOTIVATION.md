# 动机：从路线 A 的机制发现到 LCZ

本文件把路线 A（[`vlm-low-budget-audit`](https://github.com/Code-Yan-ZX/vlm-low-budget-audit)）
中已完成、可复核的机制实验，改写成路线 B 论文的 Motivation & Analysis 章节素材。
下列数值口径以 A 的证据索引为准，本仓库不重复报告；引用前请回到 A 的对应预注册/结果文件核对。

## 1. 尺度读出瓶颈（Readout Bottleneck）

用**同一批低清像素做放大对照**，而不是"高清 vs 低清"对照，可以把两件事分开：

- 缺源像素（信息真的不在图里）
- 尺度读出（信息在，但模型在小尺度上读不出来）

A 的结果表明低清错误中很大一部分属于后者。这是 LCZ 的核心动机：如果错误来自读出而非缺信息，
那么"把这块区域连同它的标签一起放大送进去"就有直接的、非参数式的收益路径。

- A 侧协议与结果：`docs/pixel_readout_probe_prereg.md`、
  `docs/pixel_readout_probe_results_20261116.md`、`docs/hawk_same_pixel_prereg_20261123.md`、
  `docs/rres_uniform18_same_pixel_prereg_20261124.md`、`docs/rres_same_pixel_external_design_20261202.md`

## 2. 局部补清的双重断层

Known-ROI 条件下确实存在可观的精度空间（A 报告约 **+7.75 ~ +14.75 pp**，按数据集/预算而异）。
但自动落地卡在两处：

### 2a. 低清定位悖论
要在低清上定位"哪里需要补清"，而定位所需的细节恰恰是低清丢掉的那部分。
A 的自动 ROI 实验在这一点上给出了接近全败的结果（**0/15**），说明这不是调参能翻过的墙。

- A 侧：`docs/rres_auto_roi_prereg_20261126.md`、`docs/rres_crop_probe_20261120.md`、
  `docs/rres_late_relocalization_prereg_20261124.md`、`docs/rres_local_reachability/`

### 2b. 补清之后的竞争字段串读
即使 ROI 给对、字段变**可读**，答案仍然会串到相邻竞争字段上。**可读 ≠ 绑对。**
这是 LCZ 真正要解决的问题，也是本仓库命名的由来。

- A 侧：`docs/rres_field_readout_prereg_20261120.md`、`docs/rres_night_binding_prereg_20261120.md`、
  `docs/rres_merger_readout_prereg_20261202.md`、`docs/rres_merger_readout_hard_addendum_20261202.md`、
  `docs/rres_roi_field_context_intervention_20261203.md`、
  `docs/rres_roi_native_field_binding_decision_20261203.md`、
  `docs/rres_roi_stvqa_field_binding_20261202.md`、`docs/binding_oracle_prereg.md`、
  `docs/binding_oracle_results.md`、`docs/rres_semantic_anchor_probe_20261127.md`

## 3. 成本盲区（为什么必须换尺度）

A 的同底座端到端壁钟审计显示：先高清编码再剪枝，在端到端壁钟上比原生缩图**慢约 2 倍**，
同时 ChartQA 还**掉约 6 pp**。也就是说，在 1K 单图上局部补采/剪枝买不到成本，也买不到精度。

结论：方法论文必须换战场。只有在 4K/8K 与多页密集文档上，整图通道预算才真正不够用，
局部补采才能省下**秒级**延迟并换取净收益。这是路线 B 的第一个前提改动。

- A 侧：`docs/EVIDENCE_ARCHIVE.md`、`docs/RESEARCH_CURRENT.md`、
  `docs/hawk_full_prereg_20261118.md`、`docs/hawk_full_results_20261120.md`、
  `Qwen_vl/scripts/rres_budget_replay/`

## 4. 由此得到的 LCZ 论点

Active Zoom / Thinking-with-Images 类模型（DeepEyes、Q-Zoom 范式）在高分辨率上确实会主动放大，
但它们放大的是**显著区域**，而不是**与题面标签相连的区域**。
于是 2b 的串读问题在这类模型上会以新的形式复现：放大发生了，绑定丢了。

LCZ 的主张：

1. 裁剪单元应当是"目标 + 标签连接闭包"，而非目标框本身 → **Label-Connected Crop**。
2. crop 必须携带可引用的全局视觉索引，防止局部显著性劫持选择 → **显式视觉索引锚定**。
3. 绑定能力要内生，不能永远靠提示词工程 → **Post-SFT / RL 对齐**，
   监督信号直接来自"可读但绑错"的对比对。
