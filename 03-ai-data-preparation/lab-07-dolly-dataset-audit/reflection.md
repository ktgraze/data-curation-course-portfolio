
# Lab 07 Reflection: Auditing an Instruction-Tuning Dataset

This audit helped me understand that evaluating a dataset for AI training involves much more than checking whether it contains enough records or whether its license permits commercial use. A dataset can be legally usable and still have limitations that affect the quality, reliability, and intended use of a model.

One of the most important parts of this assignment was examining the licensing of databricks-dolly-15k. Although the CC BY-SA 3.0 license permits commercial use, I found that the implications for modified datasets, synthetic data, and trained model weights are not equally straightforward. This reinforced the importance of distinguishing between permission to use training data and permission to distribute the resulting artifacts.

The manual quality review also demonstrated the limitations of sampling. I reviewed 64 records across eight categories and found five with minor problems. While this suggested generally good quality within my sample, I also noticed that the first page of the dataset viewer contained errors that were not reflected in my selected records. This made me question how representative a small sample can be, even when the sampling process is systematic. It showed me why larger reviews and multiple quality checks are important before using a dataset in production.

The representation analysis was another important part of the audit. Although Dolly covers a wide range of general knowledge topics, its English-only coverage and emphasis on American and European cultural references limit its suitability as a standalone training resource for a broader audience. A large dataset is not necessarily a representative dataset.

Finally, the benchmark contamination review showed me that finding no overlap in a limited sample does not establish that a dataset is free from contamination. A more comprehensive comparison would be needed to support that conclusion.

My recommendation was to adopt Dolly with conditions rather than reject it outright or approve it without qualification. Overall, this assignment helped me think about dataset selection as a combination of technical quality, legal considerations, representation, and intended use. It also reinforced that an audit should clearly communicate what was examined, what was found, and what remains uncertain.
