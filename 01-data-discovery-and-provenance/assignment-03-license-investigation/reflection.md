
# Reflection: Assignment 03 — License Detective

## What I Learned

This investigation helped me understand that identifying a license associated with a dataset is not always enough to establish that the data can be used for a particular purpose.

A repository may display a license, but that license might apply only to the software or documentation rather than the underlying dataset. It is also important to consider where the data originated and whether the original source material has its own licensing restrictions.

I learned that licensing investigations sometimes require following a chain of sources rather than relying on the dataset's primary download page.

## Challenges and Findings

The most significant challenge was the conflicting licensing information surrounding HateXplain.

The GitHub repository displayed an MIT license, but the wording referred to software and associated documentation. Meanwhile, the Hugging Face dataset was labeled CC BY 4.0.

I could not establish that either license explicitly covered all of the underlying dataset content.

Tracing the data back to its original sources introduced additional questions. The HateXplain documentation referenced posts collected from Gab, and the original Mathew et al. research described the collection process. However, I did not find a clear license for the original posts.

This demonstrated how licensing uncertainty can extend beyond the repository where a dataset is currently hosted.

## What I Would Improve

If I continued this investigation, I would attempt to obtain direct clarification from the dataset authors regarding the intended scope of the MIT and CC BY 4.0 licenses.

I would also investigate the licensing and terms associated with the original source material more thoroughly.

For a commercial application, I would document the findings and require legal review before approving the dataset for use. A repository's license label should not be treated as sufficient evidence when the scope of the license is unclear.

## Professional Relevance

Licensing and provenance are important considerations when selecting data for AI development, particularly when a model or product is intended for commercial use.

Using a dataset without understanding its licensing conditions can create legal and operational risks for an organization.

This project reinforced the importance of investigating data sources, documenting uncertainty, and knowing when a dataset should not be approved for use until additional questions have been resolved.

It also demonstrated that responsible data curation involves more than evaluating technical quality. Legal permissions and the history of the underlying data are part of determining whether a dataset is appropriate for an AI application.
