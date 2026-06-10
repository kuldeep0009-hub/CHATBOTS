# Conversational PDF Q&A System

A Retrieval-Augmented Generation (RAG) application that allows users to upload one or more PDF documents and interact with them through a conversational chat interface.

The system maintains chat history across conversations, retrieves relevant document chunks using vector search, and generates context-aware answers using a Large Language Model.

---

## Features

* Upload multiple PDF documents
* Conversational question answering
* Chat history aware retrieval
* Context-aware responses
* Semantic document search
* Vector database powered retrieval
* Multi-session support
* Streamlit-based user interface

---

## How It Works

```text
Upload PDF Documents
          ↓
Text Extraction
          ↓
Document Chunking
          ↓
Vector Embeddings
          ↓
Chroma Vector Database
          ↓
Semantic Retrieval
          ↓
LLM Response Generation
          ↓
Conversational Q&A
```

---

## Project Structure

```text
conversational-rag/
│
├── app.py
├── requirements.txt
│
├── temp.pdf
│
└── README.md
```

---

## Tech Stack

### Frontend

* Streamlit

### LLM

* Groq
* Gemma 2 9B

### Embeddings

* HuggingFace Embeddings
* all-MiniLM-L6-v2

### Vector Database

* ChromaDB

### Framework

* LangChain

### Document Processing

* PyPDFLoader
* RecursiveCharacterTextSplitter

---

## Workflow

### 1. Document Upload

Users upload one or more PDF documents through the Streamlit interface.

### 2. Text Processing

Documents are:

* Extracted
* Split into chunks
* Converted into embeddings

### 3. Vector Storage

Embeddings are stored in ChromaDB for efficient semantic retrieval.

### 4. History-Aware Retrieval

The system reformulates follow-up questions using previous conversation history before retrieving relevant context.

### 5. Response Generation

Relevant document chunks are passed to the LLM to generate concise and context-aware answers.

---

## Installation

Clone the repository:

```bash
git clone https://github.com/your-username/conversational-rag.git

cd conversational-rag
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Create a `.env` file:

```env
HF_TOKEN=your_huggingface_token
```

---

## Run Application

```bash
streamlit run app.py
```

---

## Example Queries

```text
Summarize this document.

What are the key findings?

Who is the author of this report?

What recommendations are mentioned?

Explain section 4 in simple terms.
```

---

## Key Capabilities

* Multi-turn conversations
* Follow-up question understanding
* Context preservation
* Document-grounded responses
* Semantic search over PDFs

---

## Use Cases

* Research paper analysis
* Policy document review
* Legal document assistance
* Financial report exploration
* Academic study support
* Internal knowledge base search

---

## Future Improvements

* Source citations
* Persistent vector storage
* Multi-document comparison
* OCR support for scanned PDFs
* Streaming responses
* Authentication and user management

---

## Notes

* Responses are generated only from uploaded documents.
* Chat history is maintained per session.
* Multiple PDFs can be uploaded and queried together.
* Uses Retrieval-Augmented Generation (RAG) to reduce hallucinations.
