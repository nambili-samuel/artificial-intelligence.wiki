

![Thumbnail](https://media.licdn.com/dms/image/v2/D5612AQGnuid-nR0Oyg/article-cover_image-shrink_720_1280/article-cover_image-shrink_720_1280/0/1700412265266?e=2147483647&v=beta&t=ZPbPee8PXhnm55i2PaulMAhgQmziYcGI5VqA61CJwHU)

Imagine it's your first day at an exciting new job at a fast-growing tech company, Innovatech. You're filled with a mix of anticipation and nerves, eager to make a great first impression and contribute to your team. At your desk, you find a welcoming note and company swag that fills you with pride. 

Your manager, Alex, greets you warmly and hands you a folder filled with company policies, project summaries, and technical documents—"Please keep them private," Alex adds. Feeling overwhelmed, you wonder how to process all this information efficiently. Then, a colleague, Jordan, suggests building an agent using large language models (LLMs) and RAG to summarize the documents for you.

This tutorial will guide you through leveraging LLMs and RAG to create a practical application that summarizes documents efficiently, allowing you to focus on impactful work.

---

## Table of Contents

1. [Background](#background)
2. [What is RAG?](#what-is-rag)
   - [RAG Architecture](#rag-architecture)
3. [Objectives](#objectives)
4. [Setup](#setup)
   - [Installing Required Libraries](#installing-required-libraries)
   - [Importing Required Libraries](#importing-required-libraries)
5. [Preprocessing](#preprocessing)
   - [Load the Document](#load-the-document)
   - [Splitting the Document into Chunks](#splitting-the-document-into-chunks)
6. [Embedding and Storing](#embedding-and-storing)
7. [LLM Model Construction](#llm-model-construction)
8. [Integrating LangChain](#integrating-langchain)
9. [Dive Deeper](#dive-deeper)
   - [Using Prompt Template](#using-prompt-template)
   - [Make the Conversation Have Memory](#make-the-conversation-have-memory)
   - [Wrap Up and Make it an Agent](#wrap-up-and-make-it-an-agent)
10. [Exercises](#exercises)
    - [Exercise 1: Work on Your Own Document](#exercise-1-work-on-your-own-document)
    - [Exercise 2: Return the Source from the Document](#exercise-2-return-the-source-from-the-document)
    - [Exercise 3: Use Another LLM Model](#exercise-3-use-another-llm-model)

---

## Background

### What is RAG?

Retrieval-Augmented Generation (RAG) enhances LLMs by augmenting their knowledge with additional data. This technique enables LLMs to reason about private or up-to-date information beyond their training data.

### RAG Architecture

#### Indexing

1. **Load**: Use `DocumentLoaders` to load data.
2. **Split**: Break large documents into smaller chunks using text splitters.
3. **Store**: Index and store the chunks using a vector store and embeddings.

![Indexing](https://python.langchain.com/assets/images/rag_indexing-8160f90a90a33253d0154659cf7d453f.png)

#### Retrieval and Generation

1. **Retrieve**: Fetch relevant chunks based on user queries.
2. **Generate**: Use an LLM to produce answers with retrieved data.

![Retrieval and Generation](https://python.langchain.com/assets/images/rag_retrieval_generation-1046a4668d6bb08786ef73c56d4f228a.png)

---

## Objectives

By completing this lab, you will:

- Learn to split and embed documents for efficient processing.
- Utilize IBM watsonx.ai LLMs for document summarization.
- Implement LangChain retrieval chains for tailored applications.
- Build an agent integrating LLM, LangChain, and RAG with conversational memory.

---

## Setup

### Installing Required Libraries

Run the following commands to install required libraries:

```bash
%%capture
!pip install "ibm-watsonx-ai==0.2.6"
!pip install "langchain==0.1.16" 
!pip install "langchain-ibm==0.1.4"
!pip install "huggingface==0.0.1"
!pip install "huggingface-hub==0.21.4"
!pip install "sentence-transformers==2.5.1"
!pip install "chromadb==0.4.24"
!pip install "wget==3.2"
