
# Lab 08 Reflection

This lab was one of the more interesting projects because I got to build and test a small knowledge base rather than just examine an existing dataset. I worked with official ROS 2 documentation and compared different ways of breaking the documents into chunks and retrieving information from them.

One thing I learned was how much chunking can affect retrieval. I compared fixed-size chunks with section-based chunks that followed the documentation's headings and preserved code blocks. The section-based approach split fewer code blocks and performed better with hybrid search. This made sense once I saw how much technical information depends on the surrounding explanation and code. Simply dividing everything into equal word counts can separate information that belongs together.

I also found that keyword and vector search have different strengths. Vector search was useful when a question was phrased differently from the documentation, while keyword search worked well for exact commands and technical identifiers. Hybrid search was generally more consistent, but combining the two methods did not always improve the results. In some cases, it actually pushed a useful result farther down the ranking.

The biggest surprise was that retrieving the correct information did not necessarily mean the language model would give the correct answer. Qwen2.5-0.5B-Instruct sometimes ignored or misinterpreted passages that had already been retrieved. It also invented commands when questions asked about topics that were not covered in the documentation. This showed me that a RAG system does not automatically prevent hallucinations. The retrieval process and the language model both need to be evaluated.

I also found it useful to write my evaluation questions before building the knowledge base. Grouping them by the types of problems I wanted to test made it easier to identify why retrieval failed. Reviewing the misses manually was important too, because two of the apparent failures were actually scoring errors rather than retrieval problems.

If I continued this project, I would try a larger answer model, add a reranker to the hybrid search process, and include more documentation for topics that were missing from my original collection. I would also expand the evaluation questions and test more configurations.

Overall, this lab helped me understand that building a useful knowledge base involves more than putting documents into a vector database and connecting a language model. The way documents are prepared, divided, searched, and used to generate answers all affect how reliable the final system will be.
