
# Lab 11 Reflection

## What I Learned

This lab helped me understand that generating synthetic data is not as simple as creating new records that look similar to the original dataset. I learned that synthetic data needs to be evaluated across several dimensions, including averages, ranges, group representation, and relationships between variables.

I also learned why it is important to compare synthetic data against a real reference dataset. Looking at summary statistics can make generated data appear realistic, but those statistics do not tell the whole story.

## Challenges and Findings

The most interesting finding was that my synthetic Chinstrap records had averages that were very close to the real data. The sex proportions and island representation also matched the original subset. At first, these results made the synthetic data look like a reasonable addition to the dataset.

However, comparing the relationship between flipper length and body mass revealed a major problem. The real data had a Pearson correlation of 0.642, while the synthetic data had a correlation of -0.055. This happened because the measurements were generated independently rather than preserving their relationships.

I also found that the synthetic data had a different year distribution because I deliberately generated ten records for each year. This made the data more balanced, but less representative of the original observations.

## What I Would Improve

If I repeated this project, I would use a generation method that preserves relationships between measurements instead of sampling each variable independently. I would also generate a larger synthetic sample and compare more than just averages and ranges.

I would want to evaluate the distributions and correlations more thoroughly before deciding whether the synthetic records were suitable for a particular machine learning task. I would also test whether adding the synthetic data actually improved model performance rather than assuming that increasing the number of records would help.

## Professional Relevance

This lab showed me why synthetic data should not automatically be treated as a substitute for real data. It can be useful for experimentation and addressing gaps in a dataset, but generated records can also introduce unrealistic patterns that affect a model's ability to learn.

Being able to evaluate the quality and limitations of synthetic data is an important skill in AI development. It is especially important to document which records are synthetic and understand how the generation process may affect downstream models and their results.
