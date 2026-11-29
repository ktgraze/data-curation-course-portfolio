
# Lab 04: COMPAS Recidivism Risk Score Dataset Audit

## Overview

This project examines the COMPAS Recidivism Risk Score dataset compiled by ProPublica for its *Machine Bias* investigation.

The purpose of the audit was to understand the dataset's origins, composition, collection methods, processing history, licensing, and limitations. Particular attention was given to the ethical implications of using criminal justice data to evaluate individuals and predict future behavior.

## Dataset Information

- **Dataset:** COMPAS Recidivism Risk Score Data
- **Publisher:** ProPublica
- **Original data sources:** Broward County Sheriff's Office and Broward County Clerk of Courts, Florida
- **COMPAS software provider:** Equivant, formerly Northpointe
- **Repository:** [ProPublica COMPAS Analysis](https://github.com/propublica/compas-analysis)
- **Date accessed:** September 18, 2026
- **Dataset size:** 7,214 rows and 54 columns

## 1. Motivation and Purpose

The dataset was assembled by ProPublica to independently examine the accuracy and fairness of Northpointe's proprietary COMPAS risk-assessment software.

COMPAS uses information about criminal defendants, including criminal history and other assessment responses, to estimate the likelihood of reoffending.

ProPublica compared COMPAS risk scores with actual arrest records to investigate whether the algorithm produced different outcomes across racial groups.

The investigation raised concerns about racial disparities in the algorithm's predictions, particularly the treatment of Black and White defendants.

## 2. Dataset Composition

Each row represents an individual defendant who received a COMPAS assessment in Broward County, Florida and had an available two-year follow-up period.

The dataset contains 54 columns covering several categories of information:

- **Identity and demographics:** Name, date of birth, age, sex, and race.
- **Prior criminal history:** Counts of juvenile and adult offenses.
- **Charge information:** Charge dates, descriptions, and offense classifications.
- **COMPAS assessment:** Decile scores from 1–10, categorical risk labels, and screening information.
- **Outcomes:** Two-year rearrest information and separate violent recidivism fields.

The dataset contains sensitive personal information, including demographic characteristics, criminal history, and subsequent arrest outcomes.

## 3. Collection and Provenance

ProPublica obtained two years of COMPAS scores from the Broward County Sheriff's Office through a public records request.

- **Collection period:** 2013–2014
- **Follow-up period:** Two years after each screening
- **Consent:** Defendants did not provide consent for their information to be included in the investigation.
- **Geographic scope:** Broward County, Florida.

ProPublica deliberately excluded certain records, including defendants who were not screened within 30 days of arrest and individuals who reoffended within a very short period, under one day.

These exclusions were intended to improve the reliability of the outcome data but also limited which individuals were represented.

## 4. Processing History

ProPublica documented several processing steps before producing its analysis dataset.

- Scores from assessments conducted at parole, probation, and other stages of the criminal justice system were discarded.
- The initial dataset of 18,610 people was reduced to 11,757 people after filtering.
- Multiple screenings for the same defendant were reduced to one record per person.
- Criminal history records from the Broward County Clerk of Courts were matched to COMPAS records using names and dates of birth.
- Incarceration records were obtained from the Broward County Sheriff's Office and Florida Department of Corrections.

The original raw data remains available in the ProPublica GitHub repository.

## 5. Appropriate and Inappropriate Uses

The dataset is useful for educational purposes and research into algorithmic fairness. It provides material for examining risk-assessment predictions, historical disparities, and the limitations of automated decision-making.

However, it would be unethical to use this historical dataset to make decisions about an individual's future behavior or to determine bail, sentencing, probation, or incarceration.

The data represents criminal defendants in one Florida county during a specific historical period. It should not be generalized to all criminal defendants or used to make claims about people who have never been arrested.

It also does not account for broader factors such as poverty, generational discrimination, or racial profiling that can influence arrest patterns before an individual enters the criminal justice system.

## 6. Licensing and Maintenance

ProPublica did not explicitly identify a separate license for the COMPAS analysis dataset.

Its Data Store Standard Terms of Use include restrictions on:

- Republishing or distributing the raw dataset as a standalone resource.
- Modifying the data except to update or correct it.
- Reselling or sublicensing the data.
- Charging for access to the data or selling advertising specifically against it.

The terms also require citation to ProPublica when the data is used in a publication.

ProPublica states that it does not guarantee the accuracy or completeness of its datasets and is not obligated to provide updates.

The COMPAS dataset had not been updated since its publication in 2016 at the time of the audit.

## 7. Unresolved Questions

Two issues could not be established during the investigation:

| Unresolved Question | Where I Looked |
|---|---|
| The specific funding source behind the ProPublica investigation | ProPublica's GitHub repository, the *Machine Bias* article, and the methodology article |
| An explicit license attributed specifically to the COMPAS analysis dataset | ProPublica's GitHub repository, including its README and About section |

Documenting these unknowns is important because assumptions about funding and licensing should not be presented as confirmed facts.

## Conclusion

The COMPAS dataset is a valuable educational and research resource for examining algorithmic fairness, data provenance, and the risks of automated decision-making.

However, its sensitive personal information, historical limitations, documented processing decisions, and unresolved licensing questions make it inappropriate for direct use in consequential criminal justice decisions.

The audit demonstrates why understanding a dataset's origins, limitations, and intended use is essential before incorporating it into an AI system.

## Project Materials

- `ITAI3375_Lab04_KatherineStanton.pdf` — Original submitted dataset audit.

## Skills Demonstrated

- Investigating dataset provenance and collection methods
- Understanding data composition and processing history
- Evaluating sensitive personal information
- Identifying representation and fairness concerns
- Assessing appropriate and inappropriate dataset uses
- Investigating licensing and maintenance conditions
- Documenting unresolved questions and limitations
