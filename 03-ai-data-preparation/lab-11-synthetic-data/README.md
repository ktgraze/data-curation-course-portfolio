
# Lab 11: Generate and Evaluate a Synthetic Dataset

## Overview

This project evaluated whether synthetic data could help address an underrepresented class in the Palmer Penguins dataset. I generated 30 synthetic Chinstrap penguin records and compared them with the 68 real Chinstrap records in the original dataset.

The evaluation focused on statistical similarity, group representation, measurement relationships, and whether the generated data would be appropriate for machine learning use.

## Dataset

- **Dataset:** Palmer Penguins
- **Source:** [Palmer Penguins GitHub repository](https://github.com/allisonhorst/palmerpenguins)
- **License:** CC0 1.0 Universal
- **Original records:** 344
- **Columns:** 8
- **Species:** Adelie, Chinstrap, and Gentoo

The original dataset contained 68 Chinstrap records, compared with 152 Adelie and 124 Gentoo records. I used the Chinstrap records as the reference group because they represented the smallest species group.

## Synthetic Data Generation

I used ChatGPT to generate 30 synthetic Chinstrap records based on the statistical characteristics of the original Chinstrap subset.

The generation process:
- Used the real measurement means as centers for generating values.
- Restricted measurements to the observed minimum and maximum values.
- Sampled bill length, bill depth, flipper length, and body mass independently using normal distributions.
- Used a fixed random seed of 3375.
- Maintained a balanced sex distribution of 15 females and 15 males.
- Used Dream Island for all records.
- Distributed the records evenly across 2007, 2008, and 2009.
- Added a `data_origin` column to distinguish synthetic records from real observations.

The resulting reference and synthetic groups contained 98 Chinstrap records combined.

## Statistical Comparison

The synthetic data produced averages that were relatively close to the real reference data.

| Measurement | Real Mean | Synthetic Mean |
|---|---:|---:|
| Bill length (mm) | 48.30 | 48.16 |
| Bill depth (mm) | 18.42 | 18.58 |
| Flipper length (mm) | 195.82 | 193.73 |
| Body mass (g) | 3,733.09 | 3,714.17 |

However, similar averages did not guarantee that the synthetic records preserved the relationships between measurements.

## Coverage and Representation

The synthetic records maintained the same sex proportions and island representation as the reference group.

| Category | Real Chinstrap | Synthetic Chinstrap |
|---|---:|---:|
| Total records | 68 | 30 |
| Female | 34 | 15 |
| Male | 34 | 15 |
| Island | Dream only | Dream only |
| 2007 | 26 | 10 |
| 2008 | 18 | 10 |
| 2009 | 24 | 10 |

The year distribution was deliberately balanced in the synthetic data and therefore did not match the original distribution.

## Measurement Relationships

I compared flipper length and body mass using scatterplots and Pearson correlation.

| Dataset | Pearson Correlation | Interpretation |
|---|---:|---|
| Real Chinstrap | 0.642 | Moderate positive relationship |
| Synthetic Chinstrap | -0.055 | Essentially no linear relationship |

The real data showed a positive relationship between flipper length and body mass. The synthetic data did not preserve this relationship because the measurements were generated independently.

This was an important limitation of the generation method.

## Limitations and Recommendation

The synthetic dataset was limited by its small size and simple rule-based generation process. Although the means and some group characteristics were similar to the original data, the generated records did not preserve the observed relationship between flipper length and body mass.

I recommended using the synthetic records only for limited exploratory experimentation. They should not be treated as a validated replacement for real observations or as a validation or test dataset for machine learning.

## Key Takeaways

This project demonstrated that matching individual measurement averages does not necessarily produce realistic synthetic records. Evaluating synthetic data requires looking at distributions, group representation, and relationships between variables—not just summary statistics.

## Files

- `Lab11_KatherineStanton.pdf` — Final report describing the reference dataset, generation method, statistical comparisons, limitations, and recommendation.
