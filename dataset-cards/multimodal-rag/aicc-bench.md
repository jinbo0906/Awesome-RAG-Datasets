<!-- Generated from catalog/datasets/aicc-bench.yaml. Edit the YAML source. -->
# AICC Bench

[简体中文](aicc-bench.zh-CN.md)

Full-duplex speech benchmark that tests when an assistant needs a new text search and whether the caller hears a correct answer in time.

| Field | Value |
|---|---|
| Catalog status | `source_checked` |
| Source checked on | 2026-12-30 |
| RAG role | `rag_native` |
| Primary category | `multimodal_rag` |
| Tasks | conversational_qa, evidence_retrieval, retrieval_routing |
| Modalities | audio, text |
| Gold annotation levels | span, answer |
| Evidence provenance | mixed |
| Corpus / queries / answers | external / provided / provided |
| Original data license | AICC Bench Non-Commercial Research License 1.0 + No Claude Exclusion |

`source_checked` means the cited fields were reviewed against upstream sources; it does not imply that the dataset was downloaded or its evaluator reproduced.

## Data and construction

Scripted calls pair synthesized English caller audio with MS MARCO web questions and questions about versioned software documentation. The release includes schedules, reference templates and scripts to reconstruct source-dependent fields.

Published scale: 1,092 evaluation calls across 160 timing calibration calls and 932 held-out calls. The held-out split contains 1,610 knowledge questions.

## Ground truth and evaluation

Citation spans identify support for required facts. Whether a follow-up needs a search depends on which supporting passages the assistant has already received. Answer keys include markers that require the original sources for exact reconstruction.

Official metrics: search decision F1, correct spoken answers by deadline.

Protocol: Use fixed playback on the held-out calls for the primary comparison. Preserve the order of retrieved passages and caller turns. Score the search decision and the answer heard by each deadline separately. Report response-contingent playback separately.

## When to use it

- Testing whether earlier evidence makes a new search unnecessary
- Measuring spoken answer delivery under time constraints

## Limitations and cautions

- Rebuilding search pools and exact keys requires external source snapshots
- Scripted synthetic calls cannot measure real caller satisfaction

## Access and sources

- [Official resource](https://sunggukcha.github.io/aicc-bench/)
- [Paper](https://arxiv.org/abs/2612.30293)
- [Data](https://huggingface.co/datasets/sungguk/aicc-bench)
- dataset_card: [source](https://huggingface.co/datasets/sungguk/aicc-bench) — supports `summary`, `classification`, `data.description`, `data.size`, `data.corpus`, `data.queries`, `data.answers`, `ground_truth.description`, `ground_truth.levels`, `evaluation.protocol`, `use.caveats`
- paper: [source](https://arxiv.org/abs/2612.30293) — supports `summary`, `evaluation.official_metrics`, `evaluation.protocol`, `ground_truth.description`, `use.best_for`
- repository: [source](https://huggingface.co/datasets/sungguk/aicc-bench/tree/main/scripts) — supports `evaluation.evaluator`, `data.size`, `evaluation.protocol`
- official: [source](https://huggingface.co/datasets/sungguk/aicc-bench/blob/main/LICENSE) — supports `access.license`

Original dataset licenses and access terms are set by their owners. A catalog entry does not grant redistribution rights.
