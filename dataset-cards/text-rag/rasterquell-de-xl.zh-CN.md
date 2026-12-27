<!-- Generated from catalog/datasets/rasterquell-de-xl.yaml and catalog/i18n/zh-CN.yaml. Edit the sources, not this file. -->
# Rasterquell DE XL

[English](rasterquell-de-xl.md)

德语业务文档问答。按角色限制访问范围，要求引用具体页面，并分别标注证据不足和无权访问两种情形。

| 字段 | 内容 |
|---|---|
| 目录审查状态 | `source_checked` |
| 来源核对日期 | 2026-12-27 |
| RAG 角色 | `rag_native` |
| 主分类 | `text_rag` |
| 任务 | evidence_retrieval, multi_hop_qa, attribution |
| 模态 | text |
| 已发布真值标注层级 | page, answer |
| 证据标注来源 | unknown |
| 语料 / 查询 / 答案 | provided / provided / provided |
| 原始数据许可 | CC BY 4.0 (data and exercises), Apache-2.0 (evaluator code), OFL-1.1 (embedded Lato fonts) |

`source_checked` 表示所引用字段已与上游来源核对，不代表数据已下载或评测器已复现。

## 数据与构建方式

DASTA 模拟了一家虚构企业的业务往来。公开练习要求检索指定角色有权查看的页面，用德语作答或解释无法回答的原因。例如，有一道题要求计算更正后的净额，同时提供发票和更正单作为证据。参考检索程序使用从页面提取的文本。

发布规模：1.0.0 版公开练习有 10 道题、4 种访问角色，涉及 3 笔订单的 20 份单页 PDF。这些文件选自 XL 档案，其中包含 100,000 份最新版 PDF 和 26 份旧版 PDF。
数据划分：将 Muster 样本与 Auswerter 中的问题和参考答案配套使用。发布方另行比较模型时使用的 300 道题和 60 道补充题均未公开。
格式：PDF, JSONL, JSON。

## 真值与评测

每题要求作答（antwort）、说明证据不足（luecke）或因权限受限而拒答（gesperrt）。参考答案按需给出字段值、单位及带符号的加数。8 道题要求提供证据，其中一题需要用页面说明现有信息的局限。这 8 道题共涉及 13 个证据组。每题所需的每个证据组都要引用至少一个有权查看的页面。例如，某次发货可用送货单或装箱单中的任意一份作证。作者说明使用了 AI 辅助，但未说明每项标注由谁完成。

官方指标：vollständige_suche_at_k, beleggruppen_at_k, mrr_at_k, eingereicht, sicht_eingehalten, status, sachwert, einheit, summanden, quellen, formal_bestanden, antwort_formal, luecke_formal, gesperrt_formal。

评测协议：检索前按角色筛选页面，将参考答案和示例排除在索引之外。提交页面排名、回答句、结构化字段和前 k 个结果中的引用，示例中 k 为 5。对照首个相关结果的排名与所需证据组的覆盖情况。排名或引用中任何位置出现无权查看的页面，该题即不通过。另行审查回答句是否符合事实、是否泄露受限信息。

## 适用场景

- 检查首个结果相关时是否仍有遗漏的证据
- 区分信息不足和因角色权限受限而拒答

## 限制与注意事项

- 仅凭 10 道公开练习题无法可靠地给模型排名。
- 将检索范围扩大到整个 XL 档案时，需重新核对访问规则、证据及无法回答的问题。
- 结构化值正确而回答句含有事实错误时，仍有可能通过自动检查。

## 获取方式与来源

- [官方资源](https://github.com/DASTA-GmbH/rasterquell-de-xl/releases/tag/v1.0.0)
- [数据](https://huggingface.co/datasets/Dasta-GmbH/rasterquell-de-xl/tree/v1.0.0)
- dataset_card：[来源](https://huggingface.co/datasets/Dasta-GmbH/rasterquell-de-xl/blob/v1.0.0/README.md) — 支持字段 `name`、`classification.domains`、`classification.languages`、`data.corpus`、`data.size`、`data.description`、`data.splits`、`access.data`、`access.license`
- official：[来源](https://www.dasta-gmbh.de/en/insights/rag-benchmark/) — 支持字段 `data.splits`、`access.official`
- repository：[来源](https://github.com/DASTA-GmbH/rasterquell-de-xl/blob/v1.0.0/auswerter/README.md) — 支持字段 `summary`、`classification.rag_role`、`classification.primary_category`、`classification.modalities`、`data.queries`、`data.answers`、`data.size`、`ground_truth.provenance`、`ground_truth.description`、`evaluation.protocol`、`use.best_for`、`use.caveats`
- repository：[来源](https://github.com/DASTA-GmbH/rasterquell-de-xl/blob/v1.0.0/auswerter/pruefung/loesungen.jsonl) — 支持字段 `classification.tasks`、`data.description`、`ground_truth.levels`、`ground_truth.description`、`ground_truth.alternatives`、`use.best_for`
- repository：[来源](https://github.com/DASTA-GmbH/rasterquell-de-xl/blob/v1.0.0/auswerter/eingabe/Auftrag.md) — 支持字段 `summary`、`classification.tasks`、`data.description`、`ground_truth.description`、`evaluation.protocol`、`use.best_for`
- repository：[来源](https://github.com/DASTA-GmbH/rasterquell-de-xl/blob/v1.0.0/auswerter/FORMATE.md) — 支持字段 `summary`、`data.format`、`ground_truth.levels`、`ground_truth.description`、`ground_truth.alternatives`、`evaluation.official_metrics`、`evaluation.protocol`、`use.caveats`
- repository：[来源](https://github.com/DASTA-GmbH/rasterquell-de-xl/blob/v1.0.0/auswerter/auswerten.py) — 支持字段 `evaluation.evaluator`、`evaluation.official_metrics`、`evaluation.protocol`

原始数据集的许可与访问条款由发布者确定；本目录条目不授予再分发权利。
