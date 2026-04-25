# 🧠 MultiDoc RAG Assistant

> A production-ready **Retrieval-Augmented Generation (RAG)** web application that lets you upload multiple documents and chat with them — powered by LangChain, FastAPI, FAISS, Groq (LLaMA 3.3), and Google Gemini Embeddings.

![Python](https://img.shields.io/badge/Python-3.11+-blue?logo=python)
![FastAPI](https://img.shields.io/badge/FastAPI-0.115-green?logo=fastapi)
![LangChain](https://img.shields.io/badge/LangChain-0.3-orange)
![License](https://img.shields.io/badge/License-MIT-purple)

---

## ✨ Features

- 📄 **Multi-document ingestion** — Upload PDFs, DOCX, and TXT files simultaneously
- ⚡ **Fast semantic search** — FAISS vector store with MMR (Maximal Marginal Relevance) for diverse, relevant results
- 🤖 **Conversational RAG** — Full chat history awareness via LCEL pipeline
- 🔌 **Dual LLM support** — Switch between Groq (LLaMA 3.3-70b) and Google Gemini via env var
- 🧪 **LangSmith Evaluations** — Built-in correctness & chain-of-thought evaluators
- 🚀 **CI/CD Ready** — Dockerfile + Jenkins pipeline included

---

## 🏗️ Architecture

```
User → FastAPI (main.py)
          ├── POST /upload  →  ChatIngestor  →  FAISS Index (per session)
          └── POST /chat    →  ConversationalRAG
                                  ├── Question Rewriter  (LLM + chat history)
                                  ├── FAISS Retriever    (MMR search)
                                  └── QA Chain           (LLM + context)
```

**Stack:**
| Layer | Technology |
|---|---|
| Web Framework | FastAPI + Uvicorn |
| Embeddings | Google Gemini Embedding (`models/gemini-embedding-2`) |
| LLM (default) | Groq `llama-3.3-70b-versatile` |
| LLM (alt) | Google `gemini-2.0-flash` |
| Vector Store | FAISS (CPU) |
| RAG Framework | LangChain LCEL |
| Evaluations | LangSmith |

---

## 🚀 Quick Start

### 1. Clone the repo

```bash
git clone https://github.com/vedsb/MultiDoc-RAG-Assistant.git
cd MultiDoc-RAG-Assistant
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Set up environment variables

Create a `.env` file in the project root:

```env
GROQ_API_KEY=your_groq_api_key_here
GOOGLE_API_KEY=your_google_api_key_here
LANGSMITH_API_KEY=your_langsmith_api_key_here   # optional, for evaluations

# LLM provider: "groq" (recommended) or "google"
LLM_PROVIDER=groq
```

> 🔑 Get your keys:
> - **Groq**: https://console.groq.com/keys (free tier available)
> - **Google**: https://aistudio.google.com/app/apikey (free tier available)
> - **LangSmith**: https://smith.langchain.com/ (for evaluations only)

### 4. Run the server

```bash
python main.py
```

Or with uvicorn directly:

```bash
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

### 5. Open the app

Visit **http://localhost:8000** in your browser.

---

## 🖥️ Usage

1. **Upload documents** — Drag & drop or select PDFs, DOCX, or TXT files, then click **Upload & Index**
2. **Chat** — Ask questions about your documents in natural language
3. **Multi-turn** — The assistant remembers your conversation history within a session

---

## 📡 API Reference

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/` | Serves the chat UI |
| `GET` | `/health` | Health check — returns `{"status": "ok"}` |
| `POST` | `/upload` | Upload files (multipart/form-data). Returns `{ session_id, indexed }` |
| `POST` | `/chat` | Send a message. Body: `{ session_id, message }`. Returns `{ answer }` |
| `GET` | `/docs` | Interactive Swagger UI |

### Example: Upload + Chat with `curl`

```bash
# Upload a document
curl -X POST http://localhost:8000/upload \
  -F "files=@my_document.pdf"
# → { "session_id": "session_20260425_...", "indexed": true }

# Chat with it
curl -X POST http://localhost:8000/chat \
  -H "Content-Type: application/json" \
  -d '{"session_id": "session_20260425_...", "message": "Summarize the document"}'
```

---

## ⚙️ Configuration

Edit `multi_doc_chat/config/config.yaml` to tune retrieval and model settings:

```yaml
embedding_model:
  provider: "google"
  model_name: "models/gemini-embedding-2"

retriever:
  top_k: 10
  search_type: "mmr"      # "similarity" | "mmr" | "similarity_score_threshold"
  fetch_k: 20             # candidates fetched before MMR re-ranking
  lambda_mult: 0.5        # 0 = max diversity, 1 = max relevance

llm:
  groq:
    model_name: "llama-3.3-70b-versatile"
    temperature: 0
    max_output_tokens: 2048
  google:
    model_name: "gemini-2.0-flash"
    temperature: 0
    max_output_tokens: 2048
```

Switch providers without code changes:
```env
LLM_PROVIDER=groq    # uses Groq LLaMA
LLM_PROVIDER=google  # uses Google Gemini
```

---

## 🧪 Evaluations (LangSmith)

Run automated RAG quality evaluations:

```bash
# Run with default settings
python run_evaluations.py

# Run all evaluators
python run_evaluations.py --evaluator all

# Custom parameters
python run_evaluations.py --evaluator correctness --chunk-size 500 --k 10
```

**Available evaluators:**
- `correctness` — Custom LLM-as-a-Judge using Gemini 2.5 Pro
- `cot_qa` — Chain-of-Thought QA evaluator
- `all` — Run both

Requires `LANGSMITH_API_KEY` in your `.env`.

---

## 🐳 Docker

```bash
docker build -t multidoc-rag .
docker run -p 8000:8000 --env-file .env multidoc-rag
```

---

## 📁 Project Structure

```
MultiDoc-RAG-Assistant/
├── main.py                          # FastAPI app entry point
├── run_evaluations.py               # LangSmith evaluation runner
├── requirements.txt
├── Dockerfile
├── multi_doc_chat/
│   ├── config/
│   │   └── config.yaml              # Model & retriever config
│   ├── src/
│   │   ├── document_ingestion/
│   │   │   └── data_ingestion.py    # File upload, chunking, FAISS indexing
│   │   └── document_chat/
│   │       └── retrieval.py         # LCEL RAG chain
│   ├── utils/
│   │   ├── model_loader.py          # LLM + embedding loader
│   │   └── config_loader.py         # YAML config reader
│   ├── prompts/
│   │   └── prompt_library.py        # Prompt templates
│   ├── model/
│   │   └── models.py                # Pydantic models
│   ├── exception/
│   │   └── custom_exception.py
│   └── logger/                      # Structured logging (structlog)
├── static/                          # CSS / JS assets
├── templates/
│   └── index.html                   # Chat UI
└── notebook/
    └── Evaluations.ipynb
```

---

## 🔒 Security Notes

- `.env` is in `.gitignore` — **never commit your API keys**
- Copy `.env.example` to `.env` and fill in your keys
- For production: use a secrets manager (AWS Secrets Manager, GCP Secret Manager, etc.)

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.

---

<p align="center">Built with ❤️ using LangChain · FastAPI · FAISS · Groq</p>
