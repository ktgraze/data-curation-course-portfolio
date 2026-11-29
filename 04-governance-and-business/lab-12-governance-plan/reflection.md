# Lab 12 Reflection

## What I Learned
This lab made me realize that data governance has much more components than simply access to a data set. There needs to be guidelines for collection, information needed, who makes decisions, and how a company can prove that data collection is being governed in the desired manner.
A key takeaway I had from this lab was the difference between removing identifying information and anonymizing data. It is very possible that individuals can still be identified even if names and other identifying information are removed. This makes me think more about how privacy can be threatened by seemingly benign information.

## Challenges and Findings
A very interesting part of the project for me was the opportunity to view the UCI student data set to see if there were re-identification risks in the data. I discovered that the combination of four fields was able to identify a significant number of students in the “anonymized” data set. This really made it clear why it is important to view the data set as a whole to make sure that no identification is possible.
Another lesson I learned through this project was that a governance plan needed to clearly demarcate who was responsible for what. For example, it was important for me to clearly specify that the Data Steward, Privacy Officer, Security Lead, Model Owner, etc. have different responsibilities in decision making and not simply have a “privacy team” or “security team” as the person to go to in the case of an issue.
I learned to differentiate between requirements that I was confident in, and legal questions I would need to get clarification on. I now understand that a governance plan should note that there are legal questions and who should be responsible for resolving them.

## What I Would Improve
If I were continuing with this project, I would validate the analysis of the regulatory requirements with qualified legal counsel, and also verify the university’s record retention requirements and breach notification requirements.
I would also want to validate the fairness thresholds that I set against real data from the university to ensure that my model is actually accurate and useful for all populations of students. While I have put in a process for this to occur, it would be critical that testing and monitoring occurred to actually determine if these thresholds are met.
I would also like to come up with more detailed procedures for handling requests from students for correction of their data, and to document how these corrections would be handled in subsequent iterations of the model training.

## Professional Relevance
Through this project, I was able to understand how data curation goes beyond the data itself, but ties into privacy, security, compliance, and responsible AI model development. It is clear to me that developing a model is only one step in deploying an AI system, and that a company also needs to understand what data they are using, how they are restricting access to that data, and documenting the decisions they made to develop that process and how issues are to be handled.
I think this project gave me skills that will be important for any role I have in the professional world where I am working with AI or data, particularly if that data is sensitive. It is just as important to know when to escalate issues to other people or to document uncertainty as it is to understand the technical aspects of a system.
