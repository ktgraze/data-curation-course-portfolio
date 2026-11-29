# Lab 02: Assess a Public Dataset as a Business Asset

## Overview

This project evaluates the Federal Railroad Administration (FRA) Blocked Crossings Portal as a potential business data asset. The goal was to determine whether historical railroad crossing blockage reports could help a regional trucking route planning manager in Houston identify and avoid delays.

The assessment focused on data provenance, quality, accessibility, licensing, maintenance, and fitness for the intended business use.

## Business Use Case

The proposed use case involves a regional trucking route planning manager who wants to reduce delays caused by blocked railroad crossings.

The assessment focused on York Street in Houston, Texas (Crossing ID: 288228X), which had 713 reported blockage incidents in the dataset examined.

Reports indicated that blockages commonly lasted between 30 minutes and two hours, particularly around midday and early evening. This information could help trucking managers identify potentially problematic locations and plan alternative routes.

## Dataset and Provenance

- **Dataset:** FRA Blocked Crossings Portal
- **Source:** Federal Railroad Administration, U.S. Department of Transportation
- **Geographic coverage:** United States and Washington, D.C.
- **Historical coverage:** December 2019 onward
- **Access:** Publicly accessible portal with filtering and export capabilities

The dataset contains information such as crossing identifiers, street names, cities, states, counties, railroad companies, dates, blockage durations, reasons, immediate impacts, and additional comments.

## Data Quality Assessment

The Houston-filtered dataset contained 23,696 records at the time of assessment.

| Finding | Records | Percentage / Notes |
|---|---:|---|
| Duplicate rows | 1,054 | Approximately 4.4% |
| Missing Immediate Impacts | 10,624 | Approximately 45% |
| Missing Additional Comments | 13,877 | Approximately 59% |
| Missing County | 25 | — |
| Crossing IDs associated with multiple street names | 10 IDs | Location consistency concern |
| Records sharing crossing ID and timestamp but differing in other fields | 4,608 | Potentially ambiguous or near-duplicate reports |

Some missing fields are optional in the portal, so missing values do not automatically indicate an error. However, duplicates, inconsistent crossing identifiers, and incomplete incident details require attention before the data is used for operational decisions.

The FRA's 2024 Report to Congress also identified discrepancies between portal reports and railroad Positive Train Control (PTC) data, raising concerns about the reliability of the reported information.

## FAIR Assessment

| FAIR Principle | Assessment | Evidence |
|---|---|---|
| Findable | Strong | Official public portal with searchable and filterable records |
| Accessible | Strong | Public access and downloadable Excel data |
| Interoperable | Moderate | Structured data can be exported, but some crossing IDs are associated with multiple street names |
| Reusable | Moderate | Reliability concerns, duplicates, missing fields, and licensing questions require consideration |

## Licensing Considerations

The assignment did not identify an explicit dataset license. The assessment treated the federal data as public domain based on its government source, but this should be understood as an assumption rather than a confirmed licensing determination.

## Maintenance and Shelf Life

The portal appeared to be actively maintained at the time of assessment, with recent submissions visible.

For the proposed trucking use case, a monthly data refresh was recommended to keep the information reasonably current.

## Final Recommendation

The FRA Blocked Crossings Portal could be useful as a supplemental source of information for trucking route planning. Historical blockage reports may help identify crossings that experience recurring delays.

However, the data should not be treated as a definitive record of every blockage. Before operational use, the dataset would benefit from deduplication, validation of crossing identifiers, and consideration of the FRA's documented reliability concerns.

## Project Materials

- `KatherineStanton_Lab02.pdf` — Original submitted assignment.

## Skills Demonstrated

- Evaluating public datasets for business applications
- Assessing data provenance and accessibility
- Identifying duplicates and missing values
- Applying the FAIR data principles
- Evaluating data reliability and maintenance
- Connecting data quality to operational decision-making
