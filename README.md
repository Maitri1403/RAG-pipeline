# RAG Pipeline

A Retrieval-Augmented Generation (RAG) pipeline that ingests documents, builds vector embeddings, retrieves relevant context, and generates grounded responses using a Large Language Model (LLM).

## Overview

This repository implements an end-to-end RAG workflow:
1. **Ingestion & Chunking** — Load source files (PDFs, text, Markdown, etc.) and split them into overlapping chunks.
2. **Embedding & Indexing** — Convert chunks into dense vector representations and store them in a vector index/database.
3. **Retrieval** — Query the index using similarity search (and optional reranking/filtering) to gather top-$k$ passages.
4. **Generation** — Pass retrieved context alongside the user query to an LLM with source grounding.

## Project Structure

```text
RAG-pipeline/
├── data/               # Source documents (add local files or samples)
├── src/                # Pipeline modules (loader, chunker, embedder, retriever, generator)
├── notebooks/          # Experiments and evaluation scripts
├── requirements.txt    # Python dependencies
└── README.md
