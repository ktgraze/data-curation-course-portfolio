
# Lab 07 Reflection

## What I Learned

This lab helped me understand that evaluating a dataset for AI training involves more than checking its size or whether it has a license that allows commercial use. I had to look at where the data came from, how reliable the responses were, what topics and perspectives were represented, and whether the dataset might overlap with existing evaluation benchmarks.

I also learned that permission to use a dataset for commercial purposes does not necessarily answer every question about what can be distributed after training. The CC BY-SA 3.0 license allows commercial use, but I could not establish a definitive answer about whether trained model weights or synthetic data would count as adaptations.

## Challenges and Findings

One of the more challenging parts was evaluating the dataset's quality with a limited sample. I manually reviewed 64 records across the eight categories and found five with minor issues, mostly grammar, spelling, and time-sensitive information without dates. Initially, the sample made the dataset appear very clean. However, when I looked beyond my selected records, I noticed factual errors on the first page of the dataset viewer. This showed me how a small sample can give an incomplete picture of a much larger dataset.

I also found that Dolly's coverage was more limited than its range of categories initially suggested. It is English-only and the examples I reviewed leaned toward American and European cultural references. Coding, legal, and medical content also made up relatively small portions of the dataset.

For the benchmark contamination check, I did not find exact or near matches in the TruthfulQA and SQuAD samples I checked. However, I could not conclude that the entire dataset was free of contamination because I only checked selected examples.

## What I Would Improve

If I repeated this audit, I would review a larger and more representative sample of the dataset, rather than relying on a relatively small manual review. I would also perform a more extensive benchmark comparison and investigate the licensing questions further, especially the distribution of model weights and synthetic data.

I would also look for additional datasets that could help address the gaps in language, subject coverage, and cultural representation.

## Professional Relevance

This lab helped me see why dataset evaluation is important before using data in a commercial AI system. A dataset can be useful and legally available while still having limitations that affect model quality, fairness, or distribution rights. Being able to identify those limitations and explain the conditions under which a dataset should be used is an important part of responsible AI development.

