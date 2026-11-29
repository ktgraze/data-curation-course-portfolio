
# Lab 06: Build a Small Extraction Pipeline

## Overview

This project builds and evaluates a small Python extraction pipeline using job postings for AI and data engineering positions.

The goal was to transform unstructured job posting text into structured records containing job titles, organizations, locations, pay information, and required skills.

Eight job postings were collected manually from multiple websites and saved as individual plain-text files. A provided Python notebook was then used to extract the information into a structured CSV output.

The project also evaluated extraction accuracy and documented which information was incorrectly captured, missing, or discarded.

## Source Data

Eight job postings were collected from the following sources:

- LinkedIn: Four postings
- ZipRecruiter: One posting
- CyberCoders: One posting
- Sheetz: One posting
- NVIDIA: One posting

Each posting was saved as an individual `.txt` file.

The original posting content was retained without alteration, and each text file included its source URL to preserve provenance.

All eight files were readable by the extraction pipeline.

## Tools and Technologies

The pipeline was executed in Google Colab using Python.

Libraries and modules included:

- `pandas` for working with structured data
- `re` for regular-expression-based extraction
- `pathlib` and `os` for file handling
- `csv` for structured output
- `json` for data handling

## Extraction Schema

The pipeline retained five primary fields from the provided notebook.

| Field | Extraction Method |
|---|---|
| `job_title` | First non-empty line of the posting |
| `organization` | Second non-empty line of the posting |
| `location` | Regular expression searching for a City, State format |
| `pay` | Regular expression searching for salary ranges beginning with `$` |
| `skills` | Regular expression searching for text beginning with the word `Requires` |

The source filename was also retained for each record to support traceability.

## Pipeline Results

The pipeline successfully processed all eight source files.

- **Files processed:** 8
- **File-level failures:** 0
- **Total possible field comparisons:** 40
- **Applicable comparisons:** 37
- **Correctly extracted fields:** 10
- **Incorrectly extracted fields:** 27
- **Measured accuracy:** 27.0%

The pipeline completed successfully at the file level, but the extraction rules were not reliable enough to produce consistently accurate structured records.

## Field-Level Accuracy

| Field | Correct | Applicable Comparisons | Accuracy |
|---|---:|---:|---:|
| Job title | 4 | 8 | 50.0% |
| Organization | 0 | 8 | 0.0% |
| Location | 2 | 6 | 33.3% |
| Pay | 4 | 7 | 57.1% |
| Skills | 0 | 8 | 0.0% |
| **Overall** | **10** | **37** | **27.0%** |

Three comparisons were excluded because the corresponding information was not represented in the original source files.

## What Went Wrong

The main problem was that the extraction rules assumed job postings followed a consistent format.

In practice, the postings used different layouts, headings, and wording.

Examples included:

- **Job titles:** Four records were incorrectly assigned the text `About the job` because the first line did not contain the actual job title.
- **Organizations:** The second non-empty line was often not the organization name. In several records, the location was incorrectly extracted as the organization.
- **Locations:** Two records had missing locations, while other records contained unrelated text that happened to match the City, State pattern.
- **Pay:** Two records had missing values, and one incorrectly captured `$30` rather than the actual salary range.
- **Skills:** All eight records had missing skills values because none used the exact extraction wording `Requires`.

## Information Discarded

The extraction schema did not capture all the information available in the original job postings.

Examples of information not represented in the structured output included:

- Education and degree requirements
- Job responsibilities
- Workplace setting, such as remote, hybrid, or on-site

This demonstrates how schema design influences what information survives the extraction process.

## Recommended Improvements

The most important improvement would be to replace extraction rules based on line position with rules that identify headings and labeled sections.

For example:

- Identify job titles using title labels and contextual patterns rather than assuming the first line is the title.
- Identify organization names using employer labels or recognizable organization information.
- Improve location extraction to avoid matching unrelated text.
- Refine salary extraction to distinguish actual compensation ranges from unrelated dollar amounts.
- Expand skills extraction to recognize terms such as `Qualifications`, `Skills`, and `Requirements`, rather than relying only on `Requires`.

These changes would make the pipeline more adaptable to differences in job posting formats.

## Conclusion

This project demonstrated the difference between successfully processing source files and accurately extracting useful information.

Although all eight job postings were processed without file-level failures, the overall field-level accuracy was only 27.0%.

The results showed that extraction rules must account for differences in document structure and wording. A successful extraction pipeline needs more than a working script; it also requires a suitable schema, reliable extraction rules, and validation against the original source material.

## Project Materials

- `ITAI3375_Lab06_Extraction_Pipeline_KatherineStanton.ipynb` — Original extraction pipeline notebook.
- `Lab06_TransformationRecord.pdf` — Documentation of source data, extraction rules, results, and accuracy evaluation.
- `curated_output(1).csv` — Structured output generated by the extraction pipeline.
- `requirements.txt` — Python dependencies for running the notebook.

## Skills Demonstrated

- Collecting and preserving source data
- Maintaining data provenance
- Extracting structured information from unstructured text
- Using Python and regular expressions
- Designing and evaluating a data schema
- Measuring extraction accuracy
- Identifying missing and incorrectly extracted values
- Documenting transformation decisions and data loss
- Recommending improvements to extraction workflows
