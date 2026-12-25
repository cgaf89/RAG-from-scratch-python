# RAG-from-scratch-python
Retrieval-Augmented Generation (RAG) Pipeline from Scratch
A complete, end-to-end Retrieval-Augmented Generation (RAG) question-answering pipeline built from scratch in Python without high-level frameworks like LangChain or external vector databases.
How It Works
This project implements the full 7-step RAG architecture:
1. Ingest: Loads custom domain text into memory.
2. Chunk: Tokenizes text using tiktoken (cl100k_base) and splits it into overlapping chunks to preserve context across boundaries.
3. Embed: Generates 384-dimensional vector embeddings for each chunk using SentenceTransformers (all-MiniLM-L6-v2).
4. Store: Pairs text chunks with their normalized embeddings in an in-memory vector store.
5. Retrieve: Converts user queries into embeddings and ranks chunks using NumPycosine similarity (Top-K selection).
6. Augment: Builds a structured system + user prompt instructing the LLM to answer strictly from retrieved context and politely refuse out-of-scope questions to prevent hallucinations.
7. Generate: Calls the Groq API (openai/gpt-oss-20b) to generate grounded answers.
Tech Stack
• Language: Python 3
• Tokenization: tiktoken
• Embeddings: sentence-transformers (all-MiniLM-L6-v2)
• Vector Math: NumPy
• LLM Inference: Groq API (openai/gpt-oss-20b)
How to Run
1. Open the .ipynb notebook in Google Colab (click the Open in Colab badge at the top of the notebook file).
2. Add your free API key from Groq Console in the setup cell (GROQ_API_KEY).
3. Run all cells from top to bottom.
