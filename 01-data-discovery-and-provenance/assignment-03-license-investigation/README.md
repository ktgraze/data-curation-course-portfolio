
# Assignment 03: License Detective

## Overview

This project investigates the licensing and data provenance of the **HateXplain: A Benchmark Dataset for Explainable Hate Speech Detection** dataset.

The purpose of the investigation was to determine whether the dataset could be used in a commercial AI product. Rather than relying on a single license label, the investigation followed the dataset's documentation and related source materials to identify potential conflicts and unresolved licensing questions.

## Dataset Examined

- **Dataset:** HateXplain
- **Purpose:** Benchmark dataset for explainable hate speech detection
- **Primary source:** HateXplain research paper, published at AAAI 2021
- **Underlying content:** Text posts originating from Twitter and Gab
- **Investigation focus:** Licensing, provenance, and commercial-use suitability

## Investigation Trail

The investigation examined nine sources to trace the dataset's licensing and provenance.

| Step | Source | Finding |
|---|---|---|
| 1 | [HateXplain research paper (AAAI 2021)](https://ojs.aaai.org/index.php/AAAI/article/view/17745) | Identified Twitter and Gab as sources of text data. The paper did not specify a dataset license. |
| 2 | [HateXplain GitHub repository](https://github.com/hate-alert/HateXplain) | Displayed an MIT license, but its wording referred to software and associated documentation rather than explicitly identifying the dataset. |
| 3 | [HateXplain Data README](https://github.com/hate-alert/HateXplain/blob/master/Data/README.md) | Explained that dataset.json contains selected posts from the Mathew et al. dataset with HateXplain annotations, but did not provide licensing information. |
| 4 | [HateXplain licensing issue #19](https://github.com/hate-alert/HateXplain/issues/19) | Raised the unresolved question of whether the MIT license applied to the dataset as well as the software. |
| 5 | [Mathew et al. research paper](https://cse.iitkgp.ac.in/~pawang/papers/websci19.pdf) | Described a Gab API crawl conducted from October 2016 through June 2018, collecting approximately 21.2 million posts from 341,332 accounts. No dataset license was identified. |
| 6 | [Hate-ALERT publication page](https://hate-alert.github.io/publication/) | Linked to the Mathew et al. paper but did not provide a link to the underlying dataset. |
| 7 | [Mathew et al. GitHub repository](https://github.com/hate-alert/Spread_Hate_Speech_WebSci19) | Displayed an MIT license referring to software and associated documentation, without explicitly establishing a license for the underlying dataset. |
| 8 | [HateXplain on Hugging Face](https://huggingface.co/datasets/Hate-speech-CNERG/hatexplain) | Labeled the dataset as CC BY 4.0, but the investigation did not identify documentation connecting this label to an explicit licensing statement from the authors. |
| 9 | [Stanford GloVe](https://nlp.stanford.edu/projects/glove/) | The HateXplain documentation referenced Common Crawl 840B-token GloVe vectors. Stanford identified its pretrained vectors as available under PDDL 1.0, but this did not resolve the HateXplain dataset's licensing questions. |

## Key Licensing Findings

The investigation identified several important issues.

### 1. MIT License Ambiguity

The HateXplain GitHub repository displayed an MIT license. However, the license wording referred to software and associated documentation files.

The investigation did not establish that this license explicitly covered the dataset itself.

### 2. Conflicting License Labels

The HateXplain dataset on Hugging Face was labeled CC BY 4.0, and its dataset script also identified that license.

However, the investigation did not find documentation connecting this license designation to an explicit statement from the dataset authors.

This created uncertainty because the GitHub repository displayed an MIT license while Hugging Face identified the dataset as CC BY 4.0.

### 3. Underlying Data Provenance

The HateXplain dataset incorporates posts originating from Twitter and Gab. Its documentation identifies an earlier dataset created by Mathew et al. as the source of selected Gab posts.

The original research described a large-scale Gab API collection, but the investigation did not identify a clear license for those underlying posts.

The presence of a license on the HateXplain software does not independently resolve the licensing status of the source content.

## Final Recommendation

**Recommendation: Delay commercial deployment until licensing is clarified.**

If a manager asked whether the HateXplain dataset could be used in a commercial product immediately, the recommendation would be to delay.

The investigation identified unresolved questions about whether the MIT license covers the dataset, why Hugging Face identifies the dataset as CC BY 4.0, and whether the licensing of the original source material supports the proposed use.

Before commercial deployment, the organization should obtain authoritative clarification regarding the dataset's licensing and the rights associated with its underlying source material.

## Project Materials

- `KatherineStanton_Assignment03.pdf` — Original submitted assignment.

## Skills Demonstrated

- Investigating dataset licensing
- Tracing data provenance across multiple sources
- Comparing software and dataset licensing
- Identifying conflicting license declarations
- Examining upstream data sources
- Evaluating commercial-use risks
- Making risk-based recommendations for AI data use
