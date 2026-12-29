<!-- Generated from catalog/datasets/rasterquell-de-xl.yaml. Edit the YAML source. -->
# Rasterquell DE XL

[简体中文](rasterquell-de-xl.zh-CN.md)

Question answering over German business records with role-based access, page citations and separate labels for insufficient evidence and denied access.

| Field | Value |
|---|---|
| Catalog status | `source_checked` |
| Source checked on | 2026-12-27 |
| RAG role | `rag_native` |
| Primary category | `text_rag` |
| Tasks | evidence_retrieval, multi_hop_qa, attribution |
| Modalities | text |
| Gold annotation levels | page, answer |
| Evidence provenance | unknown |
| Corpus / queries / answers | provided / provided / provided |
| Original data license | CC BY 4.0 (data and exercises), Apache-2.0 (evaluator code), OFL-1.1 (embedded Lato fonts) |

`source_checked` means the cited fields were reviewed against upstream sources; it does not imply that the dataset was downloaded or its evaluator reproduced.

## Data and construction

DASTA simulated transactions for a fictional company. In the public exercise, retrieve pages visible to the assigned role and answer in German or explain why the question cannot be answered. For example, one task asks for the net amount after a correction and requires both the invoice and the correction. The reference search uses extracted page text.

Published scale: Version 1.0.0 pairs 10 public questions with 20 single-page PDFs from three orders across four access roles. These PDFs are a subset of the XL archive of 100,000 current and 26 earlier PDF versions.
Splits: Use the Muster sample with the Auswerter questions and solutions. The publisher's separate model comparison used 300 questions and 60 additional questions. Those sets are private.
Format: PDF, JSONL, JSON.

## Ground truth and evaluation

Each question calls for an answer (antwort), a statement of insufficient evidence (luecke) or a refusal based on access rights (gesperrt). Solutions give values, units and signed summands where applicable. Eight questions require evidence, including one where a page establishes the limits of what is known. The eight questions have 13 evidence groups in total. For each question, cite at least one permitted page from each required group. For one shipment, either the delivery note or the packing list suffices. The authors report AI assistance without specifying who assigned each label.

Official metrics: vollständige_suche_at_k, beleggruppen_at_k, mrr_at_k, eingereicht, sicht_eingehalten, status, sachwert, einheit, summanden, quellen, formal_bestanden, antwort_formal, luecke_formal, gesperrt_formal.

Protocol: Apply role permissions before retrieval and keep solutions and examples out of the index. Submit ranked pages, a sentence, structured fields and citations from the top k (5 in the examples). Compare the first relevant rank with coverage of all required groups. A forbidden page anywhere in the ranking or citations fails the case. Review the sentence separately for factual accuracy and disclosure of restricted information.

## When to use it

- Detecting missing evidence after a relevant first hit
- Distinguishing insufficient information from a role-based refusal

## Limitations and cautions

- Ten public exercises are too few to rank models reliably.
- Expanding retrieval to the full XL archive requires rechecking access rules, evidence and unanswered questions.
- A correct structured value can accompany a false sentence and still pass the automatic checks.

## Access and sources

- [Official resource](https://github.com/DASTA-GmbH/rasterquell-de-xl/releases/tag/v1.0.0)
- [Data](https://huggingface.co/datasets/Dasta-GmbH/rasterquell-de-xl/tree/v1.0.0)
- dataset_card: [source](https://huggingface.co/datasets/Dasta-GmbH/rasterquell-de-xl/blob/v1.0.0/README.md) — supports `name`, `classification.domains`, `classification.languages`, `data.corpus`, `data.size`, `data.description`, `data.splits`, `access.data`, `access.license`
- official: [source](https://www.dasta-gmbh.de/en/insights/rag-benchmark/) — supports `data.splits`, `access.official`
- repository: [source](https://github.com/DASTA-GmbH/rasterquell-de-xl/blob/v1.0.0/auswerter/README.md) — supports `summary`, `classification.rag_role`, `classification.primary_category`, `classification.modalities`, `data.queries`, `data.answers`, `data.size`, `ground_truth.provenance`, `ground_truth.description`, `evaluation.protocol`, `use.best_for`, `use.caveats`
- repository: [source](https://github.com/DASTA-GmbH/rasterquell-de-xl/blob/v1.0.0/auswerter/pruefung/loesungen.jsonl) — supports `classification.tasks`, `data.description`, `ground_truth.levels`, `ground_truth.description`, `ground_truth.alternatives`, `use.best_for`
- repository: [source](https://github.com/DASTA-GmbH/rasterquell-de-xl/blob/v1.0.0/auswerter/eingabe/Auftrag.md) — supports `summary`, `classification.tasks`, `data.description`, `ground_truth.description`, `evaluation.protocol`, `use.best_for`
- repository: [source](https://github.com/DASTA-GmbH/rasterquell-de-xl/blob/v1.0.0/auswerter/FORMATE.md) — supports `summary`, `data.format`, `ground_truth.levels`, `ground_truth.description`, `ground_truth.alternatives`, `evaluation.official_metrics`, `evaluation.protocol`, `use.caveats`
- repository: [source](https://github.com/DASTA-GmbH/rasterquell-de-xl/blob/v1.0.0/auswerter/auswerten.py) — supports `evaluation.evaluator`, `evaluation.official_metrics`, `evaluation.protocol`

Original dataset licenses and access terms are set by their owners. A catalog entry does not grant redistribution rights.
