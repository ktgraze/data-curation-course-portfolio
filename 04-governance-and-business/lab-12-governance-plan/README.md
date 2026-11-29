
# Lab 12: Governance and Compliance Plan

## Overview

This project develops a governance and compliance plan for a hypothetical university early-warning model at Generic Texas University (GTU). The proposed model identifies first-year students who may be at risk of dropping out after their first-semester grades are available.

The goal is to help academic advisors identify students who may benefit from additional support, such as an advising meeting or tutoring referral.

The project uses the UCI Predict Students' Dropout and Academic Success dataset as a reference for designing a hypothetical production system using university student records.

## Project Objectives

- Identify privacy and compliance considerations associated with student data.
- Classify direct identifiers, quasi-identifiers, and sensitive information.
- Evaluate potential re-identification risks.
- Map relevant regulatory categories to the proposed project.
- Define governance roles, responsibilities, and decision-making authority.
- Establish audit checkpoints throughout the data and model lifecycle.
- Develop an incident response procedure with defined responsibilities and timelines.

## Governance Plan

The plan addresses several areas of responsible data governance:

| Area | Focus |
|---|---|
| Data and privacy | Data minimization, field classification, and re-identification risk |
| Regulatory mapping | FERPA, GDPR, Texas privacy considerations, and civil rights protections |
| Roles and decision rights | Assigning responsibility for data access, model approval, privacy, and security |
| Audit checkpoints | Reviewing data ingestion, transformations, fairness, access, and retention |
| Incident response | Containing, assessing, reporting, and documenting incidents |
| Open questions | Identifying legal, data, and design issues requiring further review |

## Key Findings

- Removing direct identifiers does not necessarily make a dataset anonymous. Combinations of quasi-identifiers can still make individuals identifiable.
- The proposed production system should use coded student IDs and limit access to individual predictions.
- Advisors should only see flags for students assigned to them.
- The model is intended to support advisor outreach, not make decisions about admissions, financial aid, or student discipline.
- Privacy, security, and fairness checks should continue after the model is deployed.
- Unverified legal questions and data gaps should be escalated to qualified university personnel rather than treated as settled conclusions.

## Project Limitations

GTU, its student records, organizational roles, and proposed deployment are fictional. The UCI dataset is used as a reference for the governance design, not as an actual production dataset.

The regulatory analysis identifies issues that require confirmation by university counsel. This project is an educational exercise and is not legal advice.

## Files

- `Lab12_KatherineStanton.docx` — Complete governance and compliance plan.
- `README.md` — Project overview and summary.
- `reflection.md` — Personal reflection on the project.

## Skills Demonstrated

- Data privacy and classification
- Re-identification risk assessment
- Data minimization
- Regulatory and compliance analysis
- AI governance planning
- Access control and security planning
- Audit and incident response design
- Responsible AI development
