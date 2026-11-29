# Reflection: Lab 03 — Compare Three Repositories for One Task

## What I Learned

This assignment helped me understand why selecting a dataset involves more than finding information that appears relevant to a project.

Three repositories can contain data about the same subject but differ significantly in licensing, provenance, quality, coverage, and maintenance.

I also learned that the type of repository matters. Government, academic, and community-driven sources can each provide useful data, but their documentation and maintenance practices may differ.

## Challenges and Findings

One of the most important parts of this comparison was evaluating the reliability and history of each dataset.

The EPA AirData/AQS repository stood out because it provides extensive documentation about its monitoring system, quality assurance, and audits. Its historical coverage and regular update schedule also made it a stronger candidate for a prediction task that could depend on current information.

The UCI dataset had clearly documented provenance and licensing, but its missing values and limited geographic and temporal coverage were important limitations.

The Kaggle dataset offered broader geographic coverage than the UCI dataset, covering 26 cities in India. However, the lack of a clearly documented transformation history made it more difficult to establish confidence in the data's provenance.

This comparison reinforced that a dataset can be openly licensed and still have limitations that affect whether it is appropriate for a particular application.

## What I Would Improve

If I continued this evaluation, I would investigate the actual structure and contents of the EPA data in more detail.

In particular, I would examine how monitoring frequency and measurement methods vary across locations and determine what preprocessing would be needed to make the data consistent.

I would also evaluate whether the available measurements support the intended next-day classification task. A repository can be a strong data source overall without necessarily containing every feature needed for a specific predictive model.

## Professional Relevance

Choosing an appropriate data source is an important part of building reliable AI systems. Poor provenance, incomplete records, inconsistent measurements, or outdated information can affect the quality of downstream analysis and model performance.

This assignment demonstrated the importance of evaluating data before using it. Rather than choosing a repository based only on subject matter or availability, I compared the evidence behind each source and made a recommendation based on the needs of the intended application.

The process is relevant to AI development because data sourcing and evaluation establish the foundation for later stages of data preparation, model training, and deployment.
