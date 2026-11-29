# Lab 08 Reflection

## What I Learned
In this lab, I learnt how the document preparation and chunking process can impact a retrieval augmented generation (RAG) system. I used the official ROS 2 documentation to create a small knowledge base and I tested how the RAG system would perform when I chunked the documentation either by fixed size or by sections.
I learnt that vector search and keyword search each have their own strengths. In vector search, when a question is asked in a different way than the documentation, the RAG system is still able to retrieve relevant information. Keyword search, on the other hand, is good when exact commands or technical identifiers are searched for. Using both vector and keyword search together (hybrid search) generally yielded better retrieval performance but it did not always work better.

## Challenges and Findings
I found that chunking has a large impact on retrieval performance. Chunking by sections seems to preserve the document structure better than fixed size chunking, particularly when it comes to the preservation of section headings and code blocks. Furthermore, the section-based chunking approach performed better with hybrid search; it was able to retrieve relevant evidence for 17 of 19 questions for which an answer could be found, compared to 15 of 19 questions for fixed size chunking.
I also found that even if the retrieval system successfully retrieves relevant documentation, the language model may provide an incorrect answer. I found that Qwen2.5-0.5B-Instruct sometimes misunderstood the information retrieved from the documentation, even going so far as to make up commands if the documentation did not contain an answer. This suggests that even if the retrieval system of a RAG works well, the RAG system may still not provide correct answers.
A couple of cases where retrieval failed were in fact errors in the scoring of the retrieval. It was useful to go through the results manually to identify when the issue was with the retrieval or the evaluation process.

## What I Would Improve
If I were to continue this project, I would first try a larger language model, and include a reranker in the hybrid search process. Additionally, I would expand the documentation to include more topics not covered in the current set of documents, such as actions, bag playback, and parameters.
To more fully test the RAG system, I would create a larger evaluation set and test with more configurations. I would also fix or remove documentation for which the summary contains outdated or even conflicting commands.

## Professional Relevance
This lab has given me experience with multiple aspects of creating a RAG system, such as document preparation, chunking, embeddings, keyword retrieval, hybrid search, and answer evaluation. These are skills that will be useful for creating AI systems based on technical documentation and other specific knowledge bases.
This lab has also made me appreciate that to create a reliable AI application, it is not sufficient to connect a language model to a set of documents. It is important to evaluate the quality of the documents, retrieval process and answer generation.
