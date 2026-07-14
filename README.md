# Enterprise RAG Knowledge Assistant

An enterprise-grade, production-style Retrieval-Augmented Generation (RAG) Knowledge Assistant. This application allows users to upload multiple documents (PDFs, SOPs, contracts, policy papers) and ask questions in natural language, receiving accurate answers backed by precise source citations.

---

## 🏗️ System Architecture

```
   ┌─────────────────────────────────────────────────────────┐
   │                       Frontend                          │
   │                    (React + Vite)                       │
   └────────────┬────────────────────────────▲───────────────┘
                │ Upload Document            │ Query / Answer
                ▼                            │
   ┌─────────────────────────────────────────┴───────────────┐
   │                       Backend                           │
   │                  (FastAPI + Uvicorn)                    │
   └────────────┬────────────────────────────▲───────────────┘
                │                            │
      [Document Ingestion]           [Retrieval & Generation]
                │                            │
                ▼                            │
   ┌──────────────────────────┐    ┌─────────┴───────────────┐
   │   Sentence Transformer   │    │      Google Gemini      │
   │  (Vector Embeddings)     │    │         (LLM)           │
   └────────────┬─────────────┘    └─────────▲───────────────┘
                │                            │
                ▼                            │ Prompt context
   ┌─────────────────────────────────────────┴───────────────┐
   │                      ChromaDB                           │
   │                 (Vector Database)                       │
   └─────────────────────────────────────────────────────────┘
```

### Ingestion Flow (Write Path)
1. **Document Upload:** User uploads multiple PDF files through the React interface.
2. **Text Extraction & Chunking:** Backend extracts text and splits it into semantic chunks.
3. **Embedding Generation:** Each chunk is converted into a high-dimensional vector using Sentence Transformers.
4. **Vector Storage:** Embeddings and metadata (filename, page number) are stored in ChromaDB.

### Retrieval & Generation Flow (Read Path)
1. **Search Query:** User enters a natural language query in the chat interface.
2. **Query Embedding:** The query is converted into a vector using the same Sentence Transformer.
3. **Similarity Search:** ChromaDB retrieves the top-K chunks most semantically similar to the query.
4. **Context Construction:** Chunks are compiled into a prompt template alongside the user's question.
5. **Generation:** Google Gemini generates the answer restricted strictly to the retrieved context.
6. **Response & Citations:** The answer is returned with references to source documents and page numbers.

---

## 🛠️ Tech Stack

- **Backend:** Python, FastAPI, Uvicorn, Pydantic, LangChain
- **Frontend:** React, Vite, Tailwind CSS
- **AI/LLM:** Google Gemini API
- **Embeddings:** Sentence Transformers (`all-MiniLM-L6-v2`)
- **Vector Database:** ChromaDB
- **Environment:** Docker, Git

---

## 📂 Folder Structure

```text
RAG BASED DOCUMENT RETRIEVAL/
├── backend/                  # Python & FastAPI service
│   ├── app/                  # Application source code
│   │   ├── api/              # API Endpoints & models
│   │   ├── core/             # Configuration & security
│   │   ├── services/         # Document chunking & LLM orchestration
│   │   └── db/               # ChromaDB client & vector store helpers
│   └── requirements.txt      # Python dependencies
├── frontend/                 # React & Vite application
├── data/                     # Vector DB sqlite files (gitignored)
└── docs/                     # Design records and technical reference
```

---

## 🚀 Getting Started

Instructions for running the application locally will be updated as we build the components.
