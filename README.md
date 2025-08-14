# 📄 PDF & Text Document Q&A with Flask, LangChain, and Ollama

This is a Flask-based web application that allows you to **upload PDF or text files**, embed them into a **vector store using FAISS**, and then **query the documents** using **LangChain** and **Ollama LLM**.
 Features
- Upload **PDF** or **TXT** files.
- Extract text (via `pdfplumber` for PDFs).
- Chunk text into manageable parts using LangChain’s `RecursiveCharacterTextSplitter`.
- Create embeddings with `OllamaEmbeddings`.
- Store embeddings in **FAISS** (in-memory vector store).
- Query documents with **retrieval-based question answering**.
- Simple HTML front-end for interaction.

Tech Stack
- **Backend:** Flask (Python)
- **LLM:** Ollama Llama2
- **Vector DB:** FAISS
- **PDF Parsing:** pdfplumber
- **LangChain Modules:** 
  - Embeddings (`OllamaEmbeddings`)
  - Text splitting (`RecursiveCharacterTextSplitter`)
  - Retrieval chain
- **Environment Variables:** `.env` (loaded via `python-dotenv`)

📂 Project Structure
