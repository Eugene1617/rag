# RAG Chatbot: Step by Step (Mphatso Store)

This repo contains step-by-step procedures for building a RAG (Retrieval-Augmented Generation) chatbot, with the output you should see at each stage.

The demo bot is a customer assistant for a fictional Malawian clothing and shoe retailer, **Mphatso Store**. It answers questions about prices, branches, returns, delivery and customer service using only the information in a knowledge base file.

## Clone the repo

```bash
git clone https://github.com/Eugene1617/rag.git
```

## Tech stack

| Part | Tool |
|---|---|
| Notebook environment | Google Colab (T4 GPU runtime recommended) |
| Vector database | ChromaDB |
| Embedding model | Hugging Face `sentence-transformers/all-MiniLM-L6-v2` |
| Generation model | Hugging Face `Qwen/Qwen2.5-1.5B-Instruct` |

## Repo structure

```
rag/
├── README.md
├── mphatso_knowledge_base.txt
│     
└── (notebook)                       
```

## How RAG works

```
Documents -> Clean -> Chunk -> Embed -> ChromaDB
                                           |
Question -> Embed -> Retrieve top chunks --+
                          |
              Chunks + Question -> LLM -> Answer
```

## Step 0: Set up Colab

1. Open the notebook in Google Colab.
2. Go to **Runtime > Change runtime type > T4 GPU**.
3. Run the cells in order, top to bottom.

## Step 1: Install libraries

```python
!pip install -q chromadb sentence-transformers transformers accelerate
```

