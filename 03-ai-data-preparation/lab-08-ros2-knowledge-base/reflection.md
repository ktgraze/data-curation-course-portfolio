
# Lab 08 Reflection

## What I Learned

This lab helped me understand how the way documents are prepared and divided can affect the performance of a retrieval-augmented generation (RAG) system. I built a small knowledge base using official ROS 2 documentation and compared fixed-size chunking with section-based chunking.

I learned that keyword search and vector search have different strengths. Vector search can find relevant information when a question is phrased differently from the documentation, while keyword search is useful for exact commands and technical identifiers. Combining the two through hybrid search generally made retrieval more consistent, although it did not always produce better results.

## Challenges and Findings

One of the biggest findings was how much chunking affected retrieval. The section-based approach preserved headings and code blocks more effectively than fixed-size chunking. It also performed better with hybrid search, retrieving evidence for 17 of the 19 answerable questions, compared with 15 of 19 for fixed-size chunking.

I was also surprised by how often the language model gave an incorrect answer even when the retrieval system found relevant documentation. Qwen2.5-0.5B-Instruct sometimes misunderstood the retrieved information and even invented commands when the documentation did not contain an answer. This showed me that retrieving relevant information does not guarantee that a RAG system will produce a correct response.

Another useful finding was that two apparent retrieval failures were actually scoring errors. Reviewing the results manually helped me distinguish problems with the evaluation process from problems with the retrieval system itself.

## What I Would Improve

If I continued this project, I would test a larger language model and add a reranker to the hybrid search process. I would also expand the documentation to include topics that were missing from my original collection, such as actions, bag playback, and parameters.

I would create a larger evaluation set and test more configurations. I would also correct or remove documentation summaries that contained outdated or conflicting commands, since inaccurate source material can affect the answers even when retrieval works as expected.

## Professional Relevance

This lab gave me practical experience with several parts of building a RAG system, including document preparation, chunking, embeddings, keyword retrieval, hybrid search, and answer evaluation. These are useful skills for developing AI systems that work with technical documentation and other specialized knowledge sources.

It also reinforced that a reliable AI application needs more than a language model connected to a collection of documents. The quality of the source material, retrieval process, and answer generation all need to be evaluated.

