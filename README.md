**Multi-Source RAG Assistant**

A simple Retrieval-Augmented Generation (RAG) assistant that combines information from PDFs and Websites to answer questions.

**Features**

1 Load multiple PDF files
2 Load website content
3 Split documents into chunks
4 Generate embeddings using Hugging Face
5 Store vectors with FAISS
6 Retrieve relevant context
7 Answer questions using TinyLlama

## Tech Stack

1 Google Colab (CPU)
2 LangChain
3 PyPDFDirectoryLoader
4 WebBaseLoader
5 Hugging Face Embeddings
6 Sentence Transformers
7 FAISS
8 Transformers
9 TinyLlama

 **Workflow**

PDFs + Websites
↓
Load Data
↓
Chunking
↓
Embeddings
↓
FAISS
↓
Retriever
↓
TinyLlama
↓
Q&A

 **Example Questions**

* What is LangChain?
* What is Hugging Face?
* What are embeddings in RAG?
* How does similarity search work?

## Goal

Build a simple multi-source RAG system that can answer questions using information from both PDFs and websites.
