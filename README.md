# Mr.HelpMate AI Project
## Introduction:
Mr. HelpMate AI is an AI-powered RAG system designed to assist with insurance-related queries. It efficiently reads information from PDF documents and generates precise responses using the LLM model from OpenAI, commonly known as gpt-3.5-turbo. This project leverages vector embeddings and a retrieval mechanism to enhance the accuracy of responses to insurance-related questions. Users can ask queries in natural language, and the system understands these questions, fetches the most relevant sections, refines the ranking using a cross-encoder, and generates well-structured responses with citations.
## Objectives:
The primary objectives of the project are as follows:
* Develop a semantic search system using the RAG (Embedding Layer, Search and Rank Layer, Generation Layer) pipeline for efficient document retrieval.
* Extract relevant information from PDF documents, store them in a structured format, and generate vector representations using both OpenAI's text-embedding-ada-002 and all-MiniLM-L6-v2 models. Subsequently, compare their outcomes and choose the most effective one among them.
* Implement a cache layer to enhance system performance by storing and retrieving previous queries and their results.

## Conclusion:
The project successfully implements a semantic search system with the RAG pipeline and cache layer. The objectives are met, and the challenges are overcome with lessons learned for future improvements. The system provides a scalable and efficient solution for document retrieval and information extraction.
