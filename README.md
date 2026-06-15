# Multi-Source RAG Assistant

A simple Retrieval-Augmented Generation (RAG) assistant that combines information from PDFs and Websites to answer questions.

## Features

* Load multiple PDF files
* Load website content
* Split documents into chunks
* Generate embeddings using Hugging Face
* Store vectors with FAISS
* Retrieve relevant context
* Answer questions using TinyLlama

## Tech Stack

* Google Colab (CPU)
* LangChain
* PyPDFDirectoryLoader
* WebBaseLoader
* Hugging Face Embeddings
* Sentence Transformers
* FAISS
* Transformers
* TinyLlama

## Workflow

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

## Example Questions

* What is LangChain?
* What is Hugging Face?
* What are embeddings in RAG?
* How does similarity search work?

## Goal

Build a simple multi-source RAG system that can answer questions using information from both PDFs and websites.
