# Lab 03: Compare Three Repositories for One Task

## Overview

This project compares three data repositories as potential sources for an air-quality prediction task.

The intended task was to use historical air-quality data to predict the following day's air-quality category:

- Good
- Moderate
- Unhealthy for Sensitive Groups

The evaluation considered licensing, provenance, data quality, geographic and temporal coverage, and repository maintenance.

## Repositories Evaluated

Three repositories representing different data source categories were examined.

| Repository | Category | Dataset |
|---|---|---|
| [EPA AirData / AQS](https://www.epa.gov/outdoor-air-quality-data) | Government | U.S. outdoor air-quality monitoring data |
| [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/501/beijing+multi+site+air+quality+data) | Academic | Beijing Multi-Site Air Quality |
| [Kaggle](https://www.kaggle.com/datasets/rohanrao/air-quality-data-in-india) | Community-driven | Air Quality Data in India (2015–2020) |

## Repository Evaluations

### 1. EPA AirData / Air Quality System (AQS)

**Risk Assessment: Low**

The EPA repository contains outdoor air-quality monitoring data collected across the United States, Puerto Rico, and the U.S. Virgin Islands.

- **License:** Public domain. The EPA states that users may download and freely use the data.
- **Provenance:** Well documented. State monitoring plans are reviewed and revised every five years, and monitoring data is uploaded to the EPA's Air Quality System.
- **Quality:** Documentation includes metadata, monitoring information, quality assurance, and audits.
- **Coverage:** Thousands of monitoring stations, with historical data extending back to 1990 and current data available through 2026 at the time of evaluation.
- **Maintenance:** Pre-generated data files are updated twice per year.

One consideration is that monitoring data is not necessarily collected at the same frequency or using the same methods across all locations. Standardization may be necessary before analysis.

### 2. UCI Beijing Multi-Site Air Quality

**Risk Assessment: Moderate**

This dataset contains hourly air-pollutant measurements from 12 nationally controlled air-quality monitoring sites in Beijing.

- **License:** Creative Commons Attribution 4.0 International (CC BY 4.0).
- **Provenance:** Well documented. Air-quality measurements came from the Beijing Municipal Environmental Monitoring Center, while meteorological data came from the China Meteorological Administration.
- **Quality:** Missing values are documented, particularly in January and February 2013.
- **Coverage:** 420,768 observations from March 2013 through February 2017, limited to the Beijing area.
- **Maintenance:** The dataset was donated to UCI in September 2019, with no documented updates identified during the assessment.

The dataset has clear licensing and provenance, but missing values, limited geographic coverage, and aging data reduce its suitability for applications requiring current information.

### 3. Kaggle: Air Quality Data in India (2015–2020)

**Risk Assessment: Moderate to High**

This dataset contains hourly and daily air-quality information from monitoring stations across 26 cities in India.

- **License:** CC0 Public Domain.
- **Provenance:** The dataset identifies India's Central Pollution Control Board as its source. However, the Kaggle uploader does not clearly explain how the data was acquired or what transformations were performed before publication.
- **Quality:** Missing or null values have been identified, and academic research using the dataset has noted the need for preprocessing.
- **Coverage:** January 1, 2015, through April 10, 2020.
- **Maintenance:** The dataset page indicated that its last update was in 2020.

The dataset offers broader geographic coverage than the UCI Beijing dataset, but its unclear transformation history and lack of recent maintenance raise concerns.

## Comparison Summary

| Evaluation Criterion | EPA AirData / AQS | UCI Beijing | Kaggle India |
|---|---|---|---|
| License | Public domain | CC BY 4.0 | CC0 |
| Provenance | Well documented | Well documented | Partially documented |
| Data quality | QA and audit documentation | Missing values documented | Missing values documented |
| Geographic coverage | United States, Puerto Rico, and U.S. Virgin Islands | Beijing | 26 cities in India |
| Historical coverage | 1990–2026 | 2013–2017 | 2015–2020 |
| Maintenance | Updated twice yearly | No recent updates documented | Last update in 2020 |
| Overall risk | Low | Moderate | Moderate to High |

## Final Recommendation

The recommended repository is **EPA AirData / AQS**.

The EPA repository was the strongest option across the evaluation criteria. Its public-domain licensing, clearly documented provenance, extensive quality-assurance information, broad geographic coverage, and historical data made it the most suitable choice.

Its twice-yearly update schedule also makes it more appropriate for a task that may depend on current air-quality information.

The UCI and Kaggle datasets offer useful alternatives, but their missing values, limited historical coverage, and lack of recent maintenance make them less suitable for this particular use case.

The EPA data would still require preprocessing and consideration of differences in monitoring frequency and measurement methods before being used for predictive modeling.

## Project Materials

- `KatherineStanton_Lab03.pdf` — Original submitted assignment.

## Skills Demonstrated

- Comparing government, academic, and community-driven data repositories
- Evaluating dataset licensing and reuse conditions
- Investigating data provenance
- Assessing data quality and missing values
- Comparing geographic and temporal coverage
- Evaluating repository maintenance
- Making evidence-based data source recommendations
