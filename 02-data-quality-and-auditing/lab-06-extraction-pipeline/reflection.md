# Reflection on Lab 06: Build a Small Extraction Pipeline

## Overview of What I Learned
This lab helped me understand the process of extracting information from unstructured text, and converting it into structured data. I learned that extracting data from text is not just about extracting data that matches a pattern. The pipeline also needs to understand the location of information, how it is labeled, and how different data sources can label the same information differently.
A key lesson from this lab was the fact that you can build an extraction pipeline that is able to process all your input files without errors, but still end up producing inaccurate output. In other words, the success of the pipeline is not just a matter of processing files. It is also important to measure the accuracy of the data at the individual field level.

## Challenges and Lessons Learned
The biggest challenge I faced with this lab was the inconsistent formatting of the job postings. Since the extraction pipeline was initially built with the assumption that the formatting of the postings would be similar, some extraction rules relied heavily on the position of a piece of text within a file. They also relied on certain text patterns that were found in the job postings.
For example, the extraction pipeline assumed that the first non-empty line in the posting was the title. This led to the extraction pipeline extracting the job title incorrectly for 4 of the 8 jobs that were processed. In this case, the extracted title was “About the job”.
Another problematic field was “skills”. In all eight records, the extracted skills field was missing. This was because the pipeline was searching for the word “Requires”. However, different job postings used different headings for the skills section, or used different phrases to refer to the skills that are required for the job.
The overall accuracy of my extraction pipeline was only 27.0%, even though the pipeline processed all eight files successfully. This highlights the importance of validating the extraction results by looking at their source information.

## How I Would Improve the Extraction Pipeline
If I were to continue with this project, I would make a few improvements to the extraction rules. First, I would try to extract the information by looking at headings, and not the position of the information in the file. I would also expand my regular expression patterns and search patterns so that they take into account the different ways in which organizations describe the requirements, qualifications, salary and location for a job.
I would also expand the schema for the output to include more information. This could include education requirements, the responsibilities of the job, or the setting of the job. This will make the dataset more useful to people who are looking at opportunities in AI and data engineering.

## Importance of Data Extraction in a Professional Context
Extraction is an important process that is used to prepare data that can be fed into AI systems. This lab demonstrated how errors in the extraction process can affect the quality of the output dataset. It is possible to extract incorrect values for fields such as job title, job organization, or job location. It is also possible to miss important data such as the skills that are required for a particular job.
It is also important to be able to identify what information is lost and what information is retained when transforming the data. This helps to ensure that the data extraction pipeline produces accurate data that can be used by others.
