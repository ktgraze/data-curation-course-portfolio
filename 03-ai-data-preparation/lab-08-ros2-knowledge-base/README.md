
# Lab 08: Build and Evaluate a Small ROS 2 Knowledge Base

## Overview

This project documents the development and evaluation of a small retrieval knowledge base built from official ROS 2 documentation. The goal was to compare chunking and retrieval strategies, identify common retrieval failures, and evaluate how well a small language model could answer technical questions using retrieved documentation.

The knowledge base contained 13 pages from the ROS 2 Lyrical Luth documentation, covering nodes, topics, services, Python tutorials, and launch files. The collection contained approximately 14,500 words.

## Knowledge Base Design

The documentation was converted into Markdown before being indexed. Version placeholders were filled in, embedded examples were included as code, and tabbed content was arranged sequentially.

Two chunking approaches were compared:

| Feature | Fixed-size chunking | Section-based chunking |
|---|---|---|
| Method | Every 200 words, without overlap | Split at headings while preserving code blocks |
| Additional context | None | Page title and heading path |
| Chunks produced | 79 | 113 |
| Average chunk size | 183 words | 140 words |
| Chunks splitting code blocks | 28 (35%) | 7 (6%) |

The section-based approach was designed to preserve the structure of the original documentation and avoid splitting code examples.

## Retrieval Methods

Three retrieval methods were tested with each chunking approach, producing six configurations:

- **Keyword search:** BM25 ranking using lower-cased words.
- **Vector search:** Sentence embeddings generated with `all-MiniLM-L6-v2` and cosine similarity.
- **Hybrid search:** Keyword and vector rankings combined using reciprocal rank fusion.

The answer-generation stage used Qwen2.5-0.5B-Instruct. The model received the top five retrieved passages and was instructed to respond with `NOT FOUND` when the documentation did not contain an answer.

## Evaluation Methodology

I prepared 23 evaluation questions before building the chunking and retrieval system. The questions were grouped to test different potential failure causes:

| Question group | Questions | Purpose |
|---|---|---|
| Control | Q01–Q03 | Basic documentation lookups |
| Wording mismatch | Q04–Q07 | Questions phrased differently from the documentation |
| Exact identifier | Q08–Q10 | Message types and exact commands |
| Chunk split | Q11–Q15 | Answers spanning code, prose, or sections |
| Multi-document | Q16–Q17 | Questions requiring information from multiple pages |
| Stale or conflicting | Q18–Q19 | Outdated or inconsistent documentation |
| Answer absent | Q20–Q23 | Questions about topics not covered by the source documents |

For answerable questions, retrieval was considered successful when a chunk containing the expected evidence appeared in the top five results. Multi-document questions required all necessary evidence to appear in the retrieved results.

Retrieval misses were also reviewed manually to distinguish genuine failures from scoring errors.

## Key Results

### Chunking and Retrieval

Section-based chunking preserved code blocks more effectively and performed better with keyword and hybrid retrieval.

After manual review corrected two scoring false negatives, hybrid search retrieved the expected evidence for:

| Chunking approach | Answerable questions with evidence retrieved |
|---|---:|
| Fixed-size | 15 of 19 |
| Section-based | 17 of 19 |

No single retrieval method performed best in every situation. Vector search was useful for plain-language questions, while keyword search was useful for exact commands and identifiers. Hybrid search was generally consistent but sometimes ranked relevant results lower than vector search alone.

### Retrieval Failure Analysis

The eight initially identified hybrid misses were reviewed manually:

- Two were scoring false negatives rather than actual retrieval failures.
- Four involved wording mismatches between the question and documentation.
- Two involved chunking problems.

The review also identified conflicting documentation summaries and topics that were missing from the document collection.

### Answer Generation

The answer-generation stage was a significant source of errors.

Across the 30 hybrid runs where retrieval had found the evidence, the small answer model produced incorrect answers in 17 runs. It also invented commands for two of the four questions whose answers were absent from the documentation.

This demonstrated that retrieving relevant evidence does not guarantee that a language model will interpret it correctly or produce a reliable answer.

## Recommendations

Based on the evaluation, the following improvements would make the knowledge base more reliable:

1. Use a larger answer-generation model and require it to quote the supporting passage.
2. Add a reranker after hybrid retrieval to improve the ordering of relevant results.
3. Correct or remove conflicting documentation summaries.
4. Expand the documentation collection to include actions, bag playback, and parameters.
5. Improve retrieval scoring by allowing multiple evidence phrases for each question.

## Limitations

- Only 19 answerable questions were used to compare retrieval performance.
- Each configuration was run once with fixed settings.
- The answer evaluations were performed by one reviewer.
- Twelve images and diagrams were not included in the text collection.
- Flattening tabbed documentation introduced some repeated content.
- The collection used one ROS 2 release, so older-release conflicts could not be fully evaluated.

## Files

- `Lab08_KatherineStanton.pdf` — Original lab report containing the knowledge base design, evaluation methodology, results, failure analysis, and recommendations.
- `README.md` — Portfolio overview of the project.
- `reflection.md` — Personal reflection on the implementation and evaluation.
