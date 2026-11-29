
# Katherine Stanton's Data Curation & AI Portfolio

A collection of projects exploring data curation, data quality, AI data preparation, retrieval systems, governance, and responsible AI development.

## About This Portfolio

This portfolio documents my work in data curation and AI through projects completed as part of **ITAI 3375: Curating DATA for AI Optimization** at Houston City College during the Fall 2026 semester.

The course and ensuing projects explore how data is discovered, evaluated, transformed, organized, and prepared for use in AI systems. They also examine the practical challenges involved in maintaining reliable datasets, building retrieval workflows, evaluating synthetic data, and making responsible decisions about data governance and quality.

My goal is to demonstrate not only how data can be prepared for AI applications, but also how to evaluate its limitations, document decisions, and understand the consequences of using it.

## Portfolio Overview

The repository is organized into five categories based on the skills and concepts demonstrated in the projects with each category folder containing a README quickly summarizing the folders contained within.

| Category | Description |
|---|---|
| [01 — Data Discovery and Provenance](01-data-discovery-and-provenance/) | Dataset discovery, business value, provenance, FAIR principles, and licensing. |
| [02 — Data Quality and Auditing](02-data-quality-and-auditing/) | Dataset auditing, data profiling, extraction accuracy, quality assessment, and remediation. |
| [03 — AI Data Preparation](03-ai-data-preparation/) | Training data evaluation, retrieval systems, annotation workflows, and synthetic data. |
| [04 — Governance and Business](04-governance-and-business/) | Governance, privacy, compliance, cost modeling, and business decisions. |
| [05 — Professional Development](05-professional-development/) | Industry research, job market analysis, and professional communication. |

Additionally, each project folder includes a README describing the project, its methods, and findings, along with a reflection on what I learned and what I would improve.

## Featured Projects

### Data Quality and Auditing

**Lab 05 — NYC Taxi Data Quality Audit**

Evaluated a sample of New York City taxi trip data across multiple quality dimensions. Identified missing values, invalid records, inconsistent tip reporting, and geographic representation gaps. Developed recommendations for improving the dataset before using it in an AI application.

### AI Data Preparation

**Lab 08 — ROS 2 Retrieval Knowledge Base**

Built and evaluated a retrieval-augmented generation (RAG) knowledge base using official ROS 2 documentation. Compared fixed-size and section-based chunking, keyword search, vector search, and hybrid retrieval. Evaluated how retrieval quality and language model behavior affected answer reliability.

**Lab 09 — Human Annotation Pipeline**

Designed a human labeling workflow for toxic comment moderation. Developed annotation guidelines, evaluated a pilot sample, identified difficult edge cases, and estimated the costs and quality controls needed to operate the pipeline.

**Lab 11 — Synthetic Data Evaluation**

Generated synthetic Chinstrap penguin records using the Palmer Penguins dataset as a reference. Compared statistical distributions and relationships between variables to evaluate whether the generated data preserved meaningful patterns from the original dataset.

### Governance and Business

**Lab 13 — Cost Model and Business Case**

Developed a cost model and business case for a proposed university First-Year Early Alert Program. Evaluated staffing requirements, projected costs, expected benefits, and break-even considerations.

## Skills and Technical Areas

The projects in this portfolio demonstrate experience and developing skills in:

- **Data discovery and provenance:** identifying data sources, evaluating documentation, and tracing data origins.
- **Data quality:** profiling datasets, identifying errors, evaluating representation, and developing remediation strategies.
- **Data preparation:** extracting information, transforming unstructured content, and organizing structured datasets.
- **AI and retrieval systems:** document chunking, embeddings, keyword search, vector search, hybrid retrieval, and RAG evaluation.
- **Human annotation:** designing labeling guidelines, escalation procedures, and quality assurance workflows.
- **Synthetic data:** generating sample data and evaluating statistical similarity and limitations.
- **Governance and responsible AI:** licensing, privacy, compliance, fairness, and appropriate data use.
- **Business communication:** cost estimation, risk assessment, and communicating technical recommendations.

## Tools and Technologies

Tools used across the projects include:

- **Programming and data analysis:** Python, pandas, regular expressions, and Matplotlib.
- **AI and retrieval:** Qwen2.5, sentence-transformer embeddings, BM25, and hybrid retrieval.
- **Data platforms and environments:** Google Colab, Google Sheets, and Hugging Face.
- **Development and documentation:** Jupyter Notebooks, Git, and GitHub.

Specific tools and dependencies are documented in the individual project folders where applicable.

## Repository Structure

```text
data-curatio-course-portfolio/
├── README.md
├── LICENSE
├── .gitignore
├── 01-data-discovery-and-provenance/
├── 02-data-quality-and-auditing/
├── 03-ai-data-preparation/
├── 04-governance-and-business/
├── 05-professional-development/
└── resources/
```

The `resources/` folder contains additional references to datasets, external sources, and course concepts used throughout the portfolio.

## Course Context

**Course:** ITAI 3375 — Curating DATA for AI Optimization  
**Program:** AI and Robotics  
**Institution:** Houston City College  
**Term:** Fall 2026

This portfolio represents selected coursework and project work completed during the course. Each project includes its own documentation, findings, and reflection.

---

*This portfolio is a continuing record of my development in data curation, AI, and responsible data practices.*
