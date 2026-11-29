# Reflection: Lab 02 — Assess a Public Dataset as a Business Asset

## What I Learned

This assignment helped me understand that a public dataset is not automatically a reliable or useful business asset just because it is accessible.

A dataset needs to be evaluated in the context of its intended use. For this project, the FRA Blocked Crossings Portal contained information that could help a trucking company identify locations with recurring railroad crossing delays. However, the usefulness of that information depended on the accuracy, completeness, and reliability of the reports.

I also gained experience applying the FAIR principles to evaluate whether a dataset is findable, accessible, interoperable, and reusable.

## Challenges and Findings

One important finding was the number of incomplete and potentially duplicated records in the Houston-filtered dataset.

The missing Immediate Impacts and Additional Comments fields initially appeared concerning, but I also had to consider that these were optional fields in the portal. This distinction helped me recognize that missing information needs to be evaluated in context.

Another significant finding was that 10 crossing IDs were associated with more than one street name. I also identified 4,608 records that shared a crossing ID and timestamp but differed in other fields.

The FRA's documented concerns about discrepancies between portal reports and railroad data reinforced the importance of not assuming that publicly available information is completely reliable.

## What I Would Improve

If I continued this project, I would investigate the duplicate and near-duplicate records more closely to determine which reports should be retained.

I would also look for additional sources of railroad crossing information that could help validate the portal's reports. Automating a monthly retrieval and quality-checking process would make the dataset easier to maintain for the proposed business use case.

## Professional Relevance

Data curation is important because the quality of a dataset affects the decisions made from it.

This project demonstrated how incomplete records, inconsistent identifiers, and reliability concerns can influence whether data is appropriate for a particular business application.

It also reinforced the importance of documenting assumptions and limitations rather than presenting a dataset as more reliable than the available evidence supports.
