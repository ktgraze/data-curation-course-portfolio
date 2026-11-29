# Lab 11 Reflection

## What I Learned
Through this lab, I learned that generating synthetic data is not simply about creating more records that appear to be the same as original data. I learned that there are various dimensions in which synthetic data should be evaluated, such as averages, ranges, representation of groups and relationships between different variables.
I also learned that it is important to compare the synthetic data to a real dataset as a reference. Even though summary statistics for a synthetic dataset may make it look quite similar to a real one, there is more to it.

## Challenges and Findings
The most interesting thing I found was that the averages for the synthetic Chinstrap records were very close to those of the real data. In addition, the proportions of the two sexes and the proportions of different islands for the synthetic data were also very similar to those of the original subset. It appeared as though the synthetic data was a good addition to the dataset.
When I compared the relationship between flipper length and body mass, I found a major issue. For the real data, the Pearson correlation was 0.642, whereas for the synthetic data, it was -0.055. This issue happened because the two variables were generated independently and their relationships were not preserved.
Another issue I found was the distribution of different years was not the same as that of the real dataset. In my synthetic data, I deliberately generated 10 records for each year, thus the synthetic dataset is more balanced than the real one.

## What I Would Improve
If I were to repeat this project, I would use a generation method that preserves the relationships between the measurements, instead of sampling variables independently. I would also generate a larger sample of synthetic data and compare it to the real data in more ways than just averages and ranges. I would compare the distribution of the synthetic data and the correlation between different variables to a greater extent before using them for a machine learning task. I would also test if the synthetic data really helps in improving performance of a machine learning task instead of assuming that more data is always better.

## Professional Relevance
Through this lab, I learned that synthetic data is not always a good substitute for real data. While it is helpful for experimentation or filling gaps in real data, it may introduce patterns to the data that do not exist in reality and thus adversely affect the performance of a machine learning task. It is important to be able to evaluate synthetic data in order to understand its strengths and limitations, especially in AI development. It is also important to keep a record of which parts of the data were generated, and how the data generation process might affect the models that use the data and their results.
