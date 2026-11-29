
# Reflection: Lab 06 — Build a Small Extraction Pipeline

## What I Learned

This assignment helped me understand how unstructured text can be transformed into structured data using a Python extraction pipeline.

I learned that extracting information is not simply a matter of finding text that matches a pattern. The pipeline also needs to understand where information appears, how it is labeled, and how different sources may organize the same information differently.

One of the biggest takeaways was that a pipeline can successfully process every file and still produce inaccurate results. File-level success and field-level accuracy measure two different things.

## Challenges and Findings

The most significant challenge was the inconsistent formatting of the eight job postings.

The original extraction rules relied heavily on line position and specific text patterns. These assumptions did not work consistently across the different websites.

For example, four of the eight job titles were incorrectly extracted as "About the job" because the pipeline assumed the first non-empty line contained the title.

The skills field was another major problem. All eight records had missing skills values because the extraction rule searched for the word "Requires", while the postings used different headings and phrases to describe qualifications and required skills.

The final measured accuracy was only 27.0%, despite all eight files being processed successfully.

This helped demonstrate why extraction results need to be validated against their original sources rather than assuming that successful processing means the output is correct.

## What I Would Improve

If I continued this project, I would redesign the extraction rules to identify headings and labeled sections rather than relying on fixed line positions.

I would also expand the regular expressions and search patterns to account for different ways organizations describe job requirements, qualifications, salary, and location.

Another improvement would be to expand the schema to preserve additional information, such as education requirements, job responsibilities, and workplace setting.

These changes would make the resulting dataset more useful for analyzing AI and data engineering job opportunities.

## Professional Relevance

Data extraction is an important part of preparing information for AI systems and downstream analysis.

This project demonstrated how errors introduced during extraction can affect the quality of an entire dataset. Incorrect job titles, organizations, locations, and missing skills information could produce misleading results if the output were used for analysis without validation.

It also reinforced the importance of documenting what information is retained and what is discarded during transformation.

A reliable data pipeline needs to do more than process files. It needs to produce accurate, traceable, and useful structured data.
