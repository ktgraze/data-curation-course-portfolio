# Lab 05 - Run a Full Quality Audit Reflection

For this assignment I learned about the importance of the quality of the data that is used for the analysis. I also learned about the various aspects or dimensions of data quality. It made clear to me that there are multiple dimensions of data quality and not all aspects like missing values, and duplicates are important. Other dimensions like representation, timeliness, consistency and traceability are important as well.
I also understood that data may be good for one application but not good for another. The Seaborn taxi dataset is a good dataset to be used for teaching purposes. However, it is not a good dataset to model taxi demand in NYC now due to its age and issues with representation.

## Challenges and Findings
One of the biggest things that I learned about the Seaborn taxi dataset is that it has an uneven representation of the various boroughs of New York City. For example, the dataset has 81.9% of the taxi pickups happening in Manhattan. On the other hand, it has only 1.5% of the pickups from Bronx and no records from Staten Island. This is a serious issue if one is trying to build a model that is trying to predict taxi demand in all the boroughs of NYC.
Another interesting finding that I made while working on this assignment is that the cleaning process also impacts the various boroughs differently. For example, I found that 3.9% of the trips from Bronx were eliminated from the cleaned dataset as compared to 0.9% of the trips from Manhattan. During the course of the manual review of 25 records, I also found that some of the records have zero passengers in them. I also noticed that all 7 sampled records where the payment was in cash had a $0 tip.
All these findings made me realize that data quality is not only about finding errors in the dataset. It is also about understanding the effect that errors and omissions in the data have on the conclusions that can be drawn from it.

## Improvements
If I were to continue working on this assignment, I would probably start by obtaining the more recent trip records from TLC and do the analysis on this new dataset. This dataset will be more representative of the taxi demand in NYC.
I would also try to find out if there are other sources of data from the TLC that could be used to make the dataset more complete by covering Staten Island as well. Another thing I would do is to ensure that we have trip identifiers for the records in the dataset so that the records can be more easily traced from the raw dataset to the cleaned dataset.

## Professional Relevance
I feel that auditing a dataset for quality is an important thing to do. This is because a model can only learn from the data that is provided to it. In case the dataset is over-representing certain locations or has misleading data, the model will likely inherit those issues.
This assignment made me realize that it is important to look at the dataset closely before we start building a model on it. It also showed me that we have to be careful about how we clean the data and that removing records may affect various groups in the dataset differently. Finally, this assignment drove home the point that we need to be able to tie our findings about data quality to actions that can be taken to remedy them.
