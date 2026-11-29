
# Lab 07: databricks-dolly-15k Dataset Audit

## Overview

This project evaluates the `databricks-dolly-15k` instruction-tuning dataset for potential use in commercial AI model development. The audit examines licensing, data provenance, response quality, representation, and possible benchmark contamination.

The dataset contains 15,011 human-written instruction and response pairs released by Databricks in 2023. It includes eight instruction categories and uses Wikipedia passages as context for selected tasks.

## Dataset Information

| Attribute | Details |
|---|---|
| Dataset | databricks-dolly-15k |
| Owner | Databricks, Inc. |
| Release year | 2023 |
| Version | 1.0 |
| Records | 15,011 |
| Dataset type | Instruction tuning |
| Columns | instruction, context, response, category |
| Languages | American English |
| License | Creative Commons Attribution-ShareAlike 3.0 (CC BY-SA 3.0) |

## Audit Methodology

The audit examined five areas:

1. **Licensing:** Reviewed the dataset's Creative Commons license and considered requirements for commercial training, attribution, modified datasets, synthetic data, model weights, and model outputs.
2. **Provenance:** Investigated the origins of the prompts, responses, and Wikipedia context passages, including how Databricks employees contributed to the dataset.
3. **Quality:** Manually reviewed 64 examples, selecting eight records from each of the eight categories using the Hugging Face Data Studio SQL Console.
4. **Representation:** Examined category distribution, language coverage, subject matter, and cultural perspectives.
5. **Contamination:** Compared selected TruthfulQA and SQuAD benchmark questions and passages against the dataset to look for exact or near matches.

## Key Findings

### Licensing and Commercial Use

The dataset is released under CC BY-SA 3.0, which permits commercial use with attribution and ShareAlike requirements for adaptations. The audit identified unresolved legal questions concerning whether trained model weights, synthetic data, and model outputs qualify as adaptations.

### Data Quality

A manual sample of 64 records found five examples with at least one minor issue (7.8%).

| Issue | Count |
|---|---:|
| Grammar or spelling | 3 |
| Time-sensitive information without a date | 2 |
| Factual errors identified in the sample | 0 |
| Total records with problems | 5 |

The sample showed generally good response quality, but the audit was limited to approximately 0.43% of the full dataset. A larger sample may reveal additional problems.

### Representation and Coverage

The dataset covers a variety of general-knowledge topics but is limited to English. The audit identified a tendency toward American and European cultural references, with comparatively little representation of South American topics in the reviewed sample.

Coding, legal, and medical content represented relatively small portions of the dataset.

### Benchmark Contamination

The audit found no exact or near matches in the selected TruthfulQA and SQuAD samples. However, the review was not a complete benchmark overlap assessment. Additional testing would be needed before relying on the dataset for model evaluation.

## Recommendation

**Adopt with conditions** for fine-tuning a commercial English-language general assistant.

Recommended conditions:

- Provide attribution to Databricks, Inc. and Wikipedia contributors.
- Release modified or filtered dataset copies under the applicable CC BY-SA 3.0 terms.
- Obtain legal review before releasing model weights or synthetic data.
- Conduct a larger manual quality review.
- Supplement the dataset with data covering additional languages, cultures, and specialized topics.
- Perform a more comprehensive benchmark contamination assessment.

## Limitations

- Only 64 of 15,011 records were manually reviewed.
- Fact-checking was limited and did not involve extensive research.
- Subjective categories such as brainstorming and creative writing were difficult to evaluate objectively.
- The initial sample appeared cleaner than some records visible elsewhere in the dataset viewer.
- The contamination review covered selected samples rather than every benchmark record.

## Files

- `Lab07_KatherineStanton.pdf` — Original lab report containing the full audit, methodology, findings, and sample log.
- `README.md` — Portfolio overview and summary of findings.
- `reflection.md` — Personal reflection on the audit and its implications.
