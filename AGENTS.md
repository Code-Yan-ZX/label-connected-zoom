# 接手说明（路线 B · label-connected-zoom）

面向高分辨率 VLM 的标签连带裁剪与绑定对齐方法研究。开始前先读
[docs/RESEARCH_CURRENT.md](docs/RESEARCH_CURRENT.md)。

## 硬性约定

- **先读证据，再动结论。** 2026-12-10 起，审计与相变证据已迁入本仓库：
  [`results/canonical_tables/`](results/canonical_tables/README.md)、
  [`docs/audit/`](docs/audit/audit_readme_en.md)、[`experiments/`](experiments/)。
  机制侧原始账本仍在同级路线 A 仓库
  [`vlm-low-budget-audit`](https://github.com/Code-Yan-ZX/vlm-low-budget-audit)（本地
  `../vlm-low-budget-audit`），引用其数字前回到该仓库的证据索引核对口径。
- **不编造数字。** 本仓库尚无自有实验结果。任何写入 docs 的性能数字必须指向
  `results/` 下的具体文件；找不到出处就写"未测"。
- **每个实验先预注册。** 在 `experiments/` 下新建 `YYYYMMDD_<name>_prereg.md`，
  写明假设、对照、判据、算力预算与止损条件，再跑。协议变更写修正案，不改原文。
- **成本口径 = 端到端真实墙钟。** 报告任何方法收益时必须同时报 wall-clock 与视觉 token 数；
  只报 token 数当成本是不可接受的（这正是路线 A 揭穿的社区盲区）。
- **结论分层。** 正式比较 / oracle 上限 / 已接触图诊断 / 接口失败 / 未执行计划，必须区分标注；
  oracle ROI 的结果不得写成方法收益。
- **冻结底座与协议。** 选定的 checkpoint、评测脚本与参数写入 `configs/` 并在预注册中引用；
  换底座等于换实验，需新开条目。

## 目录

- `docs/` 研究入口、动机、计划；`docs/audit/` 已迁入的审计叙事
- `experiments/` 预注册与修正案（含 2026-12-09/10 迁入的审计实验）
- `experiments/` 预注册与修正案
- `scripts/` 采集、放大、评测脚本
- `configs/` 冻结的运行与评测配置
- `results/` 结构化输出（JSON/JSONL），与预注册条目同名可追溯
- `figures/` 论文图表

## 两个仓库的边界（写作时必须守住）

- 路线 A 的主张限定在 **1K 单图**：整图原生降分辨率是极强对照，局部补采/剪枝买不到端到端成本。
- 路线 B 的主张限定在 **4K/8K、4K GUI、多页密集文档**：整图通道预算不足，局部补采必要，
  但必须解决绑定。
- 任何一句话如果被读成"A 说局部补采没用，B 说有用"而没有限定尺度，就是写作事故。

## 当前阻塞

阶段 0.1 已有首批实测（2026-12-10，4K GUI ScreenSpot-Pro，见
`results/canonical_tables/screenspot_resolution_phase.csv`）：在已知位置（oracle）口径下，
局部补采显著优于整图升清——整图在 2048 token 后进入精度平台期，而 256-token 全局 +
局部补清在请求 512 token 即达 95.2%。剩余阻塞是把 oracle 定位替换为自动定位
（路线 A 的自动定位失败仍是硬约束），以及 8K / 多页文档的尺度外推。
