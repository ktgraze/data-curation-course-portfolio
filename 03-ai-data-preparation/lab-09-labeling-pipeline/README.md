
# Lab 09: Labeling Pipeline Design — Toxic Comment Moderation

## Overview

This project involved designing a human labeling pipeline for toxic comment moderation. The goal was to create consistent labels that could be used to train and evaluate a filter for a public news comment section.

The project used the Civil Comments dataset from Hugging Face. I developed annotation guidelines, tested an initial version with a 25-comment pilot, revised the guidelines based on the results, and estimated the cost of labeling 10,000 comments.

## Dataset

- **Dataset:** Civil Comments
- **Source:** [Hugging Face — Civil Comments](https://huggingface.co/datasets/google/civil_comments)
- **Pilot split:** Test split (`test-00000-of-00001.parquet`)
- **Split size:** 97,320 comments
- **Unit of work:** One English-language comment, evaluated independently

The dataset includes crowd toxicity scores based on ratings from approximately ten reviewers per comment.

## Labeling Guidelines

The pipeline uses three possible outcomes:

| Outcome | Meaning |
|---|---|
| TOXIC | Hide the comment until a moderator reviews it. |
| NOT_TOXIC | Leave the comment visible. |
| ESCALATE | Send an uncertain case to an adjudicator for a final decision. |

The guidelines distinguish between attacks on people and criticism of ideas, actions, or policies. They include four primary toxicity categories, 15 edge-case examples, and specific instructions for handling uncertainty.

The guideline was revised from version 0.1 to version 0.2 after the pilot exposed gaps in the original rules.

## Platform and Workflow

I selected a self-hosted, open-source labeling framework, such as Label Studio, with a small team of hourly-paid reviewers.

The proposed workflow includes:

- Independent human labeling without model-generated pre-labels.
- A rule-code selection for each toxic label.
- Required notes when a comment is escalated.
- Double labeling and hidden gold-standard items.
- Senior review and quality audits.
- Reviewer IDs, timestamps, and guideline versions retained with exported labels.

The design also includes reviewer protections such as limited batch sizes, scheduled breaks, daily exposure limits, and a step-away option.

## Pilot Results

I tested guideline version 0.1 on 25 comments selected to cover low-toxicity, high-toxicity, and borderline examples.

| Measure | Result |
|---|---:|
| Comments labeled | 25 |
| Escalated | 8 (32%) |
| Matched crowd majority | 13 of 17 non-escalated comments |
| Escalations with a required note | 1 of 8 |
| Escalations coded CONTEXT_NEEDED | 7 of 8 |
| Median decision time | 3 seconds |

The pilot revealed gaps in the original edge-case rules, including name-calling directed at non-identity groups, generalizations about religious groups, comparisons to historical figures, and indirect insults.

I revised the guidelines to version 0.2 and added a required escalation note enforced by the labeling tool.

The pilot was completed by one labeler, so it did not measure agreement between independent reviewers. The crowd comparison was used as a reference, not as proof that either set of labels was correct.

## Quality Assurance

The proposed pipeline includes seven quality checkpoints:

1. A guideline pilot with two or three independent reviewers.
2. Blind double labeling on 20% of items.
3. Hidden gold-standard items on 5% of each batch.
4. Daily monitoring of escalation rates.
5. Required notes for escalated items.
6. Weekly senior audits.
7. Weekly review of labeling speed to identify possible rushing or overload.

The thresholds are starting assumptions and would need to be reviewed after the pipeline begins operating.

## Cost Estimate

The estimated cost for labeling 10,000 comments is approximately **$4,475**, or **$0.45 per comment**, using four reviewers.

The estimate assumes:

- 0.4 minutes per comment for the first pass.
- Four reviewers paid $20 per hour.
- 20% of comments receive a second label.
- 15% of comments go to adjudication.
- Adjudication takes two minutes per item at $35 per hour.
- Guideline development and training require 25 hours at $45 per hour.

The estimate does not include all quality-control costs. Adding the estimated cost of gold-standard items and senior audits increases the projected total to approximately **$4,950**, or **$0.50 per comment**.

These are planning assumptions rather than quoted market rates. The estimate is also sensitive to the escalation rate and time required per comment.

## Key Takeaways

This project demonstrated how annotation guidelines, pilot testing, quality assurance, and realistic cost assumptions work together in a labeling pipeline. The pilot showed that unclear edge cases can lead to high escalation rates, and that a written instruction alone may not be enough to ensure reviewers follow a required process.

It also highlighted the importance of designing labeling work responsibly. Reviewer pay, exposure limits, breaks, and support are part of building a sustainable process and protecting the quality of the resulting data.

## Files

- `Lab09_Pipeline_Design_KatherineStanton.docx` — Pipeline design, annotation guidelines, pilot findings, quality assurance plan, and cost assumptions.
- `HandAnnotated_Pilot_Labeling_Sheet.xlsx` — The 25-comment pilot, individual labels, and comparison with crowd toxicity scores.
- `ITAI3375_Lab09_Labeling_Cost_Sheet_KatherineStanton.xlsx` — Cost model and assumptions for the proposed labeling workflow.
