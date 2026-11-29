
# Lab 12 Reflection

## What I Learned

This lab helped me understand that data governance involves much more than deciding who can access a dataset. It requires clear rules about how data is collected, what information is actually needed, who is responsible for decisions, and how the organization proves that those rules are being followed.

One of the most important things I learned was the difference between removing direct identifiers and actually making data anonymous. Even when names and other identifying information are removed, combinations of ordinary fields can still make individuals identifiable. This made me think more carefully about how seemingly harmless information can create privacy risks when combined.

## Challenges and Findings

One of the more interesting parts of this project was reviewing the UCI student dataset for re-identification risks. I found that combinations of four fields could uniquely identify a substantial number of students, even though the dataset was described as anonymized. This reinforced the importance of looking at the dataset as a whole rather than evaluating each field separately.

I also found that creating a governance plan requires clearly separating responsibilities. For example, the Data Steward, Privacy Officer, Security Lead, and Model Owner each have different decision-making authority. Simply stating that a team is responsible for privacy or security would not be enough during an actual incident.

Another challenge was distinguishing between requirements I could identify and legal questions that needed further confirmation. I learned that a responsible governance plan should document uncertainty and identify who needs to resolve it instead of presenting assumptions as established facts.

## What I Would Improve

If I continued this project, I would validate the regulatory analysis with qualified legal counsel and confirm the university's actual records retention and breach notification requirements.

I would also want to test the proposed fairness thresholds against real institutional data and evaluate whether the model's predictions are accurate and useful across different student groups. The plan establishes a process for these checks, but an actual deployment would require evidence from testing and ongoing monitoring.

I would also develop more detailed procedures for handling student correction requests and documenting how those corrections affect future model training.

## Professional Relevance

This project helped me understand how data curation connects to privacy, security, compliance, and responsible AI development. Building a model is only one part of deploying an AI system. Organizations also need to understand what data they are using, limit access appropriately, document decisions, and establish procedures for handling problems.

These skills are important in professional AI and data roles, especially in organizations that work with sensitive information. Being able to identify risks, document uncertainty, and escalate issues to the appropriate people is just as important as understanding the technical side of a system.
