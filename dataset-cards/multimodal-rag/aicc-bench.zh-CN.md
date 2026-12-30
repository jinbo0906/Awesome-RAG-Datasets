<!-- Generated from catalog/datasets/aicc-bench.yaml and catalog/i18n/zh-CN.yaml. Edit the sources, not this file. -->
# AICC Bench

[English](aicc-bench.md)

全双工语音评测，考察助手何时需要再次检索文本，以及来电者能否及时听到正确答案。

| 字段 | 内容 |
|---|---|
| 目录审查状态 | `source_checked` |
| 来源核对日期 | 2026-12-30 |
| RAG 角色 | `rag_native` |
| 主分类 | `multimodal_rag` |
| 任务 | conversational_qa, evidence_retrieval, retrieval_routing |
| 模态 | audio, text |
| 已发布真值标注层级 | span, answer |
| 证据标注来源 | mixed |
| 语料 / 查询 / 答案 | external / provided / provided |
| 原始数据许可 | AICC Bench Non-Commercial Research License 1.0 + No Claude Exclusion |

`source_checked` 表示所引用字段已与上游来源核对，不代表数据已下载或评测器已复现。

## 数据与构建方式

根据脚本合成英语来电语音，问题来自 MS MARCO 网页问答和特定版本的软件文档。发布内容包括播放时间表、参考答案模板和还原依赖原始资料的字段所需的脚本。

发布规模：1,092 通评测电话中，160 通用于时间校准，932 通用于留出测试。留出测试集包含 1,610 个知识问题。

## 真值与评测

引用片段标明所需事实的依据。追问是否需要再次检索取决于助手已收到哪些支持段落。答案中的部分标记需要原始资料才能准确还原。

官方指标：search decision F1, correct spoken answers by deadline。

评测协议：主实验对留出测试集采用固定时间表播放。保留检索结果和来电者发言的先后顺序，分别评估检索决策和各个截止时间前实际听到的答案。按助手回应调整播放时机的结果应单列。

## 适用场景

- 判断已有证据能否省去一次检索
- 测量时间限制下口头答案的送达情况

## 限制与注意事项

- 重建检索库和完整答案需要另行获取原始资料快照
- 按脚本合成的通话无法衡量真实来电者的满意度

## 获取方式与来源

- [官方资源](https://sunggukcha.github.io/aicc-bench/)
- [论文](https://arxiv.org/abs/2612.30293)
- [数据](https://huggingface.co/datasets/sungguk/aicc-bench)
- dataset_card：[来源](https://huggingface.co/datasets/sungguk/aicc-bench) — 支持字段 `summary`、`classification`、`data.description`、`data.size`、`data.corpus`、`data.queries`、`data.answers`、`ground_truth.description`、`ground_truth.levels`、`evaluation.protocol`、`use.caveats`
- paper：[来源](https://arxiv.org/abs/2612.30293) — 支持字段 `summary`、`evaluation.official_metrics`、`evaluation.protocol`、`ground_truth.description`、`use.best_for`
- repository：[来源](https://huggingface.co/datasets/sungguk/aicc-bench/tree/main/scripts) — 支持字段 `evaluation.evaluator`、`data.size`、`evaluation.protocol`
- official：[来源](https://huggingface.co/datasets/sungguk/aicc-bench/blob/main/LICENSE) — 支持字段 `access.license`

原始数据集的许可与访问条款由发布者确定；本目录条目不授予再分发权利。
