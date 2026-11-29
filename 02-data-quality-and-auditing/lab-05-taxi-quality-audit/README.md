
# Lab 05: Run a Full Quality Audit

## Overview

This project performs a full data quality audit of the Seaborn `taxis` dataset, which contains 6,433 New York City taxi trips from February and March 2019.

The audit examined seven dimensions of data quality, included a manual review of 25 records, and evaluated representation and equity across New York City's five boroughs.

The goal was to determine whether the dataset was suitable for its intended purpose and whether it could reasonably support real-world modeling.

## Dataset and Source

- **Dataset:** Seaborn `taxis`
- **Original data source:** New York City Taxi & Limousine Commission (TLC)
- **Repository:** [Seaborn Data GitHub Repository](https://github.com/mwaskom/seaborn-data)
- **Cleaning script:** [Taxis processing script](https://github.com/mwaskom/seaborn-data/blob/master/process/taxis.py)
- **Original TLC data:** [NYC TLC Trip Record Data](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page)
- **Records audited:** 6,433
- **Columns:** 14
- **Time period:** February–March 2019

The dataset is a sample of TLC trip records maintained in the Seaborn repository. It is intended primarily for teaching and demonstrating data visualization rather than real-world predictive modeling.

## Manual Sample Review

I manually reviewed 25 records to check for issues that might not be obvious from automated profiling.

Findings included:

- One clear error: row 4092 recorded zero passengers.
- Seven cash trips showed a recorded tip of $0.
- Seventeen of the 25 sampled records had no issues of note.

The cash-trip tip values were likely related to tips not being recorded by drivers rather than proof that cash-paying passengers did not tip.

## Seven Dimensions of Data Quality

### 1. Completeness

Pickup location information was the most important missing field for the intended analysis.

- 26 trips (0.4%) were missing pickup location information.

### 2. Uniqueness

- No exact duplicate records were identified.
- Nineteen pickup times were shared by 38 trips, but manual examination determined that these represented distinct trips with different values.

### 3. Validity

- 96 trips (1.5%) recorded zero passengers.
- These values were likely placeholders for missing passenger counts.

### 4. Consistency

The dataset used standardized TLC codes for location names.

However, all 1,812 cash trips recorded a $0 tip, while 90.1% of card trips had a recorded tip. This suggests that cash tips may not have been captured consistently.

### 5. Representation

The borough distribution was significantly imbalanced.

| Borough | Share of Pickups | Share of NYC Residents |
|---|---:|---:|
| Manhattan | 81.9% | Approximately 19% |
| Bronx | 1.5% | Approximately 17% |
| Staten Island | 0% | Not represented |

This imbalance could cause a model trained on the dataset to underestimate demand outside Manhattan.

### 6. Timeliness

All 6,433 trips came from February and March 2019.

Although the dataset remains suitable for its intended educational purpose, it does not reflect changes in taxi ridership following the COVID-19 pandemic in March 2020.

### 7. Traceability

The raw data is available in the Seaborn GitHub repository, and the cleaned dataset can be compared with the original sample.

However, the absence of individual trip IDs makes it difficult to trace records back to matching TLC records.

## Additional Equity Findings

The audit included four equity checks.

One important finding was that the cleaning process removed 3.9% of Bronx trips compared with 0.9% of Manhattan trips.

This demonstrates that data cleaning can affect groups differently and may introduce or worsen representation problems.

Staten Island could not be evaluated fully because it was not included or was not identified in the dataset.

## Remediation Plan

| Problem | Severity | Recommended Remediation |
|---|---|---|
| Staten Island absent and Bronx underrepresented | High | Add TLC for-hire vehicle trips and sample each borough according to its actual trip volume |
| All records from March 2019 or earlier | High for current modeling | Replace with the most recent full month of TLC data and rerun the audit |
| No trip ID available | Medium | Retain TLC VendorID and location IDs or introduce a generated trip key |
| Cash trips show $0 tips | Medium | Recode cash-trip tips as missing rather than zero |
| Zero passenger counts | Low | Flag as unknown and exclude from passenger-count analysis |

## Final Assessment

The Seaborn taxi dataset is appropriate for its intended purpose as a teaching and data visualization resource.

However, it is not suitable for real-world taxi demand modeling without substantial changes.

The dataset would need to be updated with recent TLC records, its borough representation would need to be addressed, and identified data quality issues would need to be remediated before it could support operational predictions.

## Project Materials

- `Lab05auditandremediation.pdf` — Original audit report and remediation plan.
- `KatherineStanton_ITAI3375_Lab05_Quality_Audit(1).ipynb` — Jupyter notebook containing the audit, analysis, and visualizations.
- `requirements.txt` — Python dependencies for running the notebook.

## Skills Demonstrated

- Performing a structured data quality audit
- Applying seven dimensions of data quality
- Conducting manual record sampling
- Evaluating representation and equity
- Identifying data cleaning impacts
- Creating data visualizations
- Developing a prioritized remediation plan
