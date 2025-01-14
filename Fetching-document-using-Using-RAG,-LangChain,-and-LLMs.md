![Thumbnail](https://learnopencv.com/wp-content/uploads/2024/04/rag-with-llms-1.gif)

Imagine it's your first day at an exciting new job at a fast-growing tech company, Innovatech. You're filled with a mix of anticipation and nerves, eager to make a great first impression and contribute to your team. As you find your way to your desk, decorated with a welcoming note and some company swag, you can't help but feel a surge of pride. This is the moment you've been working towards, and it's finally here.

Your manager, Alex, greets you with a warm smile. "Welcome aboard! We're thrilled to have you with us. I have sent you a folder. Inside this folder, you'll find everything you need to get up to speed on our company policies, culture, and the projects your team is working on. Please keep them private."

You thank Alex and open the folder, only to be greeted by a mountain of documents. Manuals, guidelines, technical documents, project summaries, and more await you. It's overwhelming. You think to yourself, "How am I supposed to absorb all of this information in a short time? And they are private and I cannot just upload it to GPT to summarize them."

"Why not create an agent to read and summarize them for you, and then you can just ask it?" your colleague, Jordan, suggests with an encouraging grin. You're intrigued, but uncertain; the world of large language models (LLMs) is one that you've only scratched the surface of. Sensing your hesitation, Jordan elaborates, "Imagine having a personal assistant who's not only exceptionally fast at reading but can also understand and condense the information into easy-to-digest summaries. That's what an LLM can do for you, especially when enhanced with LangChain and Retrieval-Augmented Generation (RAG) technology."

"But, how do I get started? And how long will it take to set up something like that?" you ask. Jordan says, "Let's dive into a project that will not only help you tackle this immediate challenge but also equip you with a skill set that's becoming indispensable in this field."

So, this project steps you through the fascinating world of LLMs and RAG, starting from the basics of what these technologies are, to building a practical application that can read and summarize documents for you. By the end of this tutorial, you have a working tool capable of processing the pile of documents on your desk, allowing you to focus on making meaningful contributions to your projects sooner.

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

## Background

### What is RAG?

One of the most powerful applications enabled by LLMs is sophisticated question-answering (Q&A) chatbots. These are applications that can answer questions about specific source information. These applications use a technique known as [Retrieval-Augmented Generation](https://python.langchain.com/docs/how_to/#document-loaders) (RAG). RAG is a technique for augmenting LLM knowledge with additional data, which can be your own data.

LLMs can reason about wide-ranging topics, but their knowledge is limited to public data up to the specific point in time that they were trained. If you want to build AI applications that can reason about private data or data introduced after a model’s cut-off date, you must augment the knowledge of the model with the specific information that it needs. The process of bringing the appropriate information and inserting it into the model prompt is known as RAG.

LangChain has a number of components that are designed to help build Q&A applications, and RAG applications more generally.

### RAG Architecture

A typical RAG application has two main components:

1. **Indexing**: A pipeline for ingesting data from a source and indexing it. This usually happens offline.
2. **Retrieval and Generation**: The actual RAG chain, which takes the user query at runtime and retrieves the relevant data from the index, then passes that to the model.

The most common full sequence from raw data to answer looks like the following examples.

## Objectives

[Add objectives here]

## Setup

### Installing Required Libraries

[Add installation steps here]

### Importing Required Libraries

[Add import steps here]

## Preprocessing

### Load the Document

[Add document loading steps here]

### Splitting the Document into Chunks

[Add document splitting steps here]

## Embedding and Storing

[Add embedding and storing steps here]

## LLM Model Construction

[Add model construction steps here]

## Integrating LangChain

[Add LangChain integration steps here]

## Dive Deeper

### Using Prompt Template

[Add prompt template steps here]

### Make the Conversation Have Memory

[Add memory steps here]

### Wrap Up and Make it an Agent

[Add agent wrapping steps here]

## Exercises

### Exercise 1: Work on Your Own Document

[Add exercise 1 steps here]

### Exercise 2: Return the Source from the Document

[Add exercise 2 steps here]

### Exercise 3: Use Another LLM Model

[Add exercise 3 steps here]