
# Reflection: Lab 04 — COMPAS Dataset Audit

## What I Learned

This assignment helped me understand how important it is to examine the history and context of a dataset, especially when it contains sensitive information about people.

I learned that understanding a dataset requires more than knowing its columns and row count. It is also necessary to investigate how the information was collected, what was excluded, how the data was processed, and what decisions the data might influence.

The COMPAS dataset was particularly interesting because it was assembled to investigate an existing algorithm used in the criminal justice system. It demonstrated how automated risk assessments can have serious consequences for individuals.

## Challenges and Findings

One important part of this audit was tracing the processing history of the dataset.

ProPublica reduced the original records through filtering, removed multiple screenings for the same individual, and combined COMPAS records with criminal history and incarceration information from other public sources.

I also found that the dataset contained sensitive information, including names, dates of birth, race, sex, criminal history, and future arrest outcomes.

Another important finding was that the dataset was limited to Broward County, Florida, and reflected a specific historical period. It would therefore be misleading to generalize its findings to criminal defendants across the United States today.

The licensing investigation also demonstrated that publicly accessible data does not necessarily have an unrestricted license. ProPublica's Standard Terms of Use included restrictions that needed to be considered before reuse.

## What I Would Improve

If I continued this audit, I would investigate the dataset's licensing conditions further and attempt to obtain clarification about the specific terms that apply to the COMPAS analysis dataset.

I would also examine the processing steps in greater technical detail by reproducing some of ProPublica's filtering and analysis using the original raw data.

This would provide a better understanding of how the processing decisions affected the final dataset and its representation of different groups.

## Professional Relevance

This project reinforced that data quality and responsible AI development are closely connected.

A dataset can be useful for research while still being inappropriate for a real-world application. This is especially important when automated systems influence decisions about people's freedom, opportunities, or access to services.

Understanding consent, privacy, representation, provenance, and licensing is essential when working with sensitive datasets.

The COMPAS audit demonstrated that responsible data curation involves asking not only whether data can be used, but also whether it should be used for a particular purpose.
