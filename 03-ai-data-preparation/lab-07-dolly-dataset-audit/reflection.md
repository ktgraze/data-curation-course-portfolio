# Lab 07 Reflection

## What I Learned
In this lab, I learned that data evaluation for AI training is more complicated than just checking the size of the dataset or whether it has a license that allows commercial use. I also had to consider the source of the data, the reliability of the responses, the coverage of topics and perspectives, and the possibility of dataset overlap with existing evaluation benchmarks.
Further, I learned that having permission to use a dataset commercially doesn’t necessarily mean all questions regarding distribution after training are resolved. While the CC BY-SA 3.0 license permits commercial use, I wasn’t able to come to a definitive conclusion on whether or not model weights or synthetic data from a trained model would be considered adaptations.

## Challenges and Findings
One of the most challenging tasks in this lab was to perform an evaluation of the dataset quality. With limited sampling, I was able to manually evaluate 64 records across all eight categories, of which five records had minor issues, such as grammar/spelling and time-sensitive information without dates. With my initial sampling of the data, it seemed to be very clean. But when I evaluated records beyond the sample, I found a few cases with factual errors on the first page of the dataset viewer. This reinforced my awareness that a limited sample of a large dataset is not a complete picture.
I also noticed that while the Dolly dataset covers a range of categories, its coverage is limited by a few factors. The dataset is only in English, and it seems to have a bias towards American and European cultural references. I also found that the coverage in a few categories, such as coding, legal, and medical are relatively small.
In the context of benchmark contamination, I did not find any exact or near matches in the sample of TruthfulQA and SQuAD benchmarks that I checked. However, I couldn’t claim that the entire dataset was contamination free since I only checked a few samples.

## What I Would Improve
If I were to repeat this lab, I would have sampled a larger and more representative portion of the dataset, instead of just manually checking a relatively small sample. I would also have checked for benchmark contamination to a greater extent, and explored the licensing questions further, specifically those regarding the distribution of model weights and synthetic data.
Additionally, I would explore the possibility of adding additional datasets to improve the current dataset’s language and subject coverage, and representation of other cultures.

## Professional Relevance
I think this lab helped me understand the importance of dataset evaluation before using it for commercial AI purposes. A dataset can be useful and available, but have limitations that need to be considered before using it. As such, it is important to be able to identify those limitations and explain the conditions under which a given dataset should be used.

