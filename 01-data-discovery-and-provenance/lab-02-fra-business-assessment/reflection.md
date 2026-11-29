# Lab 02 - Assess a Public Dataset as a Business Asset Reflection

I learned that a public dataset is not automatically a good dataset just because it is accessible. A dataset needs to be evaluated in the context of how it is intended to be used. In this project, the FRA Blocked Crossings Portal contains information that would be useful to a trucking company in identifying places where there are recurring delays on railroad crossings. However, it is necessary to consider the quality and reliability of the reports in the dataset in order to assess the potential usefulness of the information.
I was also able to apply the FAIR principles to assess whether this dataset is findable, accessible, interoperable, and reusable.

## What I found challenging
I found it important to realize that the Houston-filtered dataset contained a lot of incomplete and potentially duplicate records.
Initially, the lack of information in the Immediate Impacts and Additional Comments fields was concerning. However, I then realized that these are optional fields in the portal so I had to think about the context in which information is missing.
A more significant finding was that 10 crossing IDs were reported under multiple street names. I was also able to find 4,608 records that matched on the crossing ID and timestamp, but differed on other fields. The fact that the FRA has concerns about discrepancies between the information in the portal and information from the railroads added to the importance of not simply assuming that the portal is a completely reliable source of information.

## What I would do differently
If I were to continue to work on this project, I would look more closely at the duplicate and near-duplicate records to determine which reports should be retained in the dataset.
I would also attempt to find other sources for information about railroad crossings that could be used to validate information in the FRA portal. I would automate the process of retrieving the dataset from the portal each month, as well as the quality-checking process, in order to make this dataset easier to maintain for the proposed use case.

## Professional Relevance
Data curation is important because the quality of the dataset will affect the decisions made using that dataset. In this project, I was able to show that a dataset may not be appropriate for a particular use case if the records are incomplete, the identifiers are not consistent, or the data is not reliable. It is also important to document the assumptions made and the limitations of a dataset so that it is not presented as more reliable than it is.
