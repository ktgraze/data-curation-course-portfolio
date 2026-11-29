
# Reflection: Lab 05 — Run a Full Quality Audit

## What I Learned

This assignment helped me understand how data quality issues can affect the usefulness of a dataset, even when the data appears structured and ready for analysis.

I worked through seven dimensions of data quality and learned that evaluating a dataset requires looking beyond missing values and duplicates. Representation, timeliness, consistency, and traceability can be just as important depending on the intended use.

I also learned that a dataset can be appropriate for one purpose while being unsuitable for another. The Seaborn taxi dataset works well as a teaching resource, but its age and representation problems make it unsuitable for current taxi demand modeling.

## Challenges and Findings

One of the most significant findings was the uneven representation of New York City's boroughs.

Manhattan accounted for 81.9% of pickups, while the Bronx accounted for only 1.5%, and Staten Island was absent altogether. This would create a serious problem for a model intended to predict taxi demand across the entire city.

Another important finding was that the cleaning process affected boroughs differently. The cleaned dataset removed 3.9% of Bronx trips compared with 0.9% of Manhattan trips.

The manual review of 25 records also helped identify issues that might otherwise be overlooked. One record contained zero passengers, and all seven sampled cash trips showed a $0 tip.

These findings reinforced that data quality is not just about whether a dataset contains errors. It is also about understanding how those errors and omissions affect the conclusions drawn from the data.

## What I Would Improve

If I continued this audit, I would obtain more recent TLC trip records and repeat the analysis using a dataset that better reflects current taxi demand.

I would also investigate the missing representation of Staten Island and determine whether additional TLC data sources could provide a more complete picture of trips across all five boroughs.

Another improvement would be to preserve or introduce reliable trip identifiers so that records could be traced more effectively between raw and cleaned datasets.

## Professional Relevance

Data quality auditing is important because models learn from the information provided to them. If a dataset overrepresents certain locations or contains misleading values, a model may reproduce those problems in its predictions.

This assignment demonstrated why data should be examined before it is used for modeling. It also showed that cleaning decisions need to be evaluated carefully because removing records can affect different groups unequally.

The experience reinforced the importance of connecting data quality findings to practical remediation steps rather than simply documenting problems.
