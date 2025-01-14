

![Thumbnail](https://media.licdn.com/dms/image/v2/D5612AQGnuid-nR0Oyg/article-cover_image-shrink_720_1280/article-cover_image-shrink_720_1280/0/1700412265266?e=2147483647&v=beta&t=ZPbPee8PXhnm55i2PaulMAhgQmziYcGI5VqA61CJwHU)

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

One of the most powerful applications enabled by LLMs is sophisticated question-answering (Q&A) chatbots. These are applications that can answer questions about specific source information. These applications use a technique known as Retrieval-Augmented Generation (RAG). RAG is a technique for augmenting LLM knowledge with additional data, which can be your own data.

LLMs can reason about wide-ranging topics, but their knowledge is limited to public data up to the specific point in time that they were trained. If you want to build AI applications that can reason about private data or data introduced after a model’s cut-off date, you must augment the knowledge of the model with the specific information that it needs. The process of bringing the appropriate information and inserting it into the model prompt is known as RAG.

LangChain has a number of components that are designed to help build Q&A applications, and RAG applications more generally.

### RAG Architecture

A typical RAG application has two main components:

1. **Indexing**: A pipeline for ingesting data from a source and indexing it. This usually happens offline.
2. **Retrieval and Generation**: The actual RAG chain, which takes the user query at runtime and retrieves the relevant data from the index, then passes that to the model.

The most common full sequence from raw data to answer looks like the following examples.

#### Indexing

1. **Load**: First, you must load your data. This is done with DocumentLoaders.
2. **Split**: Text splitters break large Documents into smaller chunks. This is useful both for indexing data and for passing it into a model because large chunks are harder to search and won’t fit in a model’s finite context window.
3. **Store**: You need somewhere to store and index your splits so that they can later be searched. This is often done using a VectorStore and Embeddings model.

![Indexing](https://python.langchain.com/assets/images/rag_indexing-8160f90a90a33253d0154659cf7d453f.png)

#### Retrieval and Generation

1. **Retrieve**: Given a user input, relevant splits are retrieved from storage using a retriever.
2. **Generate**: A ChatModel / LLM produces an answer using a prompt that includes the question and the retrieved data.

![Retrieval and Generation](https://python.langchain.com/assets/images/rag_retrieval_generation-1046a4668d6bb08786ef73c56d4f228a.png)

## Objectives

After completing this lab, you will be able to:

- Master the technique of splitting and embedding documents into formats that LLMs can efficiently read and interpret.
- Know how to access and utilize different LLMs from IBM watsonx.ai, selecting the optimal model for their specific document processing needs.
- Implement different retrieval chains from LangChain, tailoring the document retrieval process to support various purposes.
- Develop an agent that uses integrated LLM, LangChain, and RAG technologies for interactive and efficient document retrieval and summarization, making conversation have memory.

## Setup

For this lab, you are going to use the following libraries:

- `ibm-watsonx-ai` for using LLMs from IBM's watsonx.ai
- `LangChain` for using its different chain and prompt functions
- `Hugging Face` and `Hugging Face Hub` for their embedding methods for processing text data
- `SentenceTransformers` for transforming sentences into high-dimensional vectors
- `Chroma DB` for efficient storage and retrieval of high-dimensional text vector data
- `wget` for downloading files from remote systems

### Installing Required Libraries

The following required libraries are not preinstalled in the Skills Network Labs environment. You must run the following cell to install them:

Note: The version has been pinned here to specify the version. It's recommended that you do this as well. Even though the library will be updated in the future, the library could still support this lab work.

The document, which is provided in a TXT format, outlines some company policies and serves as an example data set for the project. This is the load step in Indexing. LangChain is used to split the document and create chunks. It helps you divide a long story (document) into smaller parts, which are called chunks, so that it's easier to handle.

For the splitting process, the goal is to ensure that each segment is as extensive as if you were to count to a certain number of characters and meet the split separator. This certain number is called chunk size. Let's set 1000 as the chunk size in this project. Though the chunk size is 1000, the splitting is happening randomly. This is an issue with LangChain. CharacterTextSplitter uses \n\n as the default split separator. You can change it by adding the separator parameter in the CharacterTextSplitter function; for example, separator="\n".

###Embedding and Storing
In this step, you're taking the pieces of the story, your "chunks," converting the text into numbers, and making them easier for your computer to understand and remember by using a process called "embedding." Think of embedding like giving each chunk its own special code. This code helps the computer quickly find and recognize each chunk later on.

You do this embedding process during a phase called "Indexing." The reason why is to make sure that when you need to find specific information or details within your larger document, the computer can do so swiftly and accurately. The following code creates a default embedding model from Hugging Face and ingests them to Chromadb. As `%%capture` is used to capture the installation, you won't see the output process. But once the installation is done, you will see a number beside the cell. 

###Other Contributors
**Sina Nazeri:** I am grateful to have had the opportunity to work as a Research Associate, Ph.D., and IBM Data Scientist. Through my work, I have gained experience in unraveling complex data structures to extract insights and provide valuable guidance.

**Wojciech Fulmyk:** As a data scientist at the Ecosystems Skills Network at IBM and a Ph.D. candidate in Economics at the University of Calgary, I bring a wealth of experience in unraveling complex problems through the lens of data. What sets me apart is my ability to seamlessly merge technical expertise with effective communication, translating intricate data findings into actionable insights for stakeholders at all levels.

Importing Required Libraries It is recommended that you import all required libraries in one place (here):

```python
%%capture
!pip install "ibm-watsonx-ai==0.2.6"
!pip install "langchain==0.1.16" 
!pip install "langchain-ibm==0.1.4"
!pip install "huggingface==0.0.1"
!pip install "huggingface-hub==0.21.4"
!pip install "sentence-transformers==2.5.1"
!pip install "chromadb==0.4.24"
!pip install "wget==3.2"

# You can use this section to suppress warnings generated by your code:
def warn(*args, **kwargs):
    pass
import warnings
warnings.warn = warn
warnings.filterwarnings('ignore')

from langchain.document_loaders import TextLoader
from langchain.text_splitter import CharacterTextSplitter
from langchain.vectorstores import Chroma
from langchain.embeddings import HuggingFaceEmbeddings
from langchain.chains import RetrievalQA
from langchain.prompts import PromptTemplate
from langchain.chains import ConversationalRetrievalChain
from langchain.memory import ConversationBufferMemory

from ibm_watsonx_ai.foundation_models import Model
from ibm_watsonx_ai.metanames import GenTextParamsMetaNames as GenParams
from ibm_watsonx_ai.foundation_models.utils.enums import ModelTypes, DecodingMethods
from ibm_watson_machine_learning.foundation_models.extensions.langchain import WatsonxLLM
import wget