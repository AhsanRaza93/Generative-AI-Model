### AI Research Assistant

An AI-powered Research Assistant built using Retrieval-Augmented Generation (RAG) to process research papers, perform semantic search, and generate context-aware answers using locally running Large Language Models (LLMs).

Features

PDF document ingestion and text extraction.
Text cleaning and intelligent chunking.
Semantic embeddings using Sentence Transformers.
FAISS vector database for similarity search.
GPU-accelerated embedding generation using CUDA.
Local LLM integration using Ollama.
Context-aware answer generation using RAG.
Automated testing using Pytest.

Tech Stack

Language: Python 3.12
Deep Learning: PyTorch
Embeddings: Sentence Transformers (all-MiniLM-L6-v2)
Vector Database: FAISS
LLM: Ollama (Qwen 2.5 3B)
Frontend: Streamlit (planned)
PDF Processing: PyMuPDF
Testing: Pytest
GPU: NVIDIA CUDA

Architecture

Research PDFs
     |
     v
PDF Ingestion & Text Extraction
     |
     v
Text Cleaning & Chunking
     |
     v
Embedding Generation
     |
     v
FAISS Vector Database
     |
     v
Semantic Retrieval
     |
     v
Context Building
     |
     v
Ollama (Qwen 2.5 3B)
     |
     v
Context-Aware Answers

Testing Results

Total Tests: 40
Passed: 40
Failed: 0
Framework: Pytest

Run tests using:

bash
python -m pytest tests/ -v

Development Status

Python environment setup
PDF ingestion and preprocessing
Text chunking
Embedding generation
FAISS vector indexing
Semantic retrieval
Ollama integration
RAG backend implementation
Unit testing (40 passed)
Streamlit frontend
PDF upload interface
AI chat interface
Source citations
End-to-end integration testing

Objective

To build a reliable, locally powered AI research assistant that simplifies academic research through intelligent document retrieval, semantic search, and Generative AI.

⭐ If you find this project interesting, consider giving it a star!
