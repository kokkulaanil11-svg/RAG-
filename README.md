# Distributed Document Ingestion & RAG Pipeline

A production-ready, distributed pipeline for ingesting documents and answering questions using Retrieval-Augmented Generation (RAG).

## Architecture

```
┌─────────────┐     ┌──────────────┐     ┌─────────────┐
│  REST API   │────▶│  Redis Queue │────▶│   Workers   │
│  (FastAPI)  │     │  (Celery)    │     │  (Celery)   │
└─────────────┘     └──────────────┘     └─────────────┘
       │                                        │
       │                              ┌─────────▼─────────┐
       │                              │  Ingestion Pipeline│
       │                              │  ┌──────────────┐  │
       │                              │  │  Doc Loader  │  │
       │                              │  │  Chunker     │  │
       │                              │  │  Embedder    │  │
       │                              └──┤  VectorStore │  │
       │                                 └──────────────┘  │
       │                                        │          │
       │                              ┌─────────▼──────────┤
       ▼                              │   ChromaDB / FAISS │
┌─────────────┐                      └────────────────────┘
│  RAG Query  │
│  Retriever ─┤──▶ Embedder ──▶ VectorStore ──▶ LLM
│  Generator  │
└─────────────┘
```

## Features

- **Multi-format ingestion**: PDF, DOCX, TXT, Markdown, HTML, URLs
- **Distributed processing**: Celery workers with Redis for scalable, async document ingestion
- **Pluggable vector stores**: ChromaDB (default) or FAISS
- **Dual LLM support**: OpenAI GPT or Anthropic Claude
- **REST API**: FastAPI with OpenAPI docs, async endpoints
- **Task monitoring**: Flower dashboard for Celery workers
- **Docker Compose**: One-command local deployment

## Quick Start

```bash
# 1. Clone and install
git clone https://github.com/anilcloud8/distributed-rag-pipeline.git
cd distributed-rag-pipeline
bash scripts/setup.sh

# 2. Configure environment
cp .env.example .env
# Edit .env — add OPENAI_API_KEY (required)

# 3. Start infrastructure
docker-compose up -d redis chroma

# 4. Start API + worker
uvicorn src.api.main:app --reload --port 8080 &
celery -A src.workers.celery_app worker --loglevel=info
```

Open **http://localhost:8080/docs** for the interactive API docs.

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/ingest/upload` | Upload a document (PDF, DOCX, TXT, MD, HTML) |
| `POST` | `/ingest/url` | Ingest a document from a URL |
| `GET`  | `/ingest/status/{task_id}` | Check ingestion task status |
| `DELETE` | `/ingest/collection/{name}` | Delete a collection |
| `POST` | `/query/ask` | Ask a question (RAG) |
| `POST` | `/query/search` | Semantic search without LLM |
| `GET`  | `/health` | Health check |

## Usage Example

```bash
# Upload a PDF
curl -X POST http://localhost:8080/ingest/upload \
  -F "file=@document.pdf" \
  -F "collection=my_docs"

# Check task status
curl http://localhost:8080/ingest/status/<task_id>

# Ask a question
curl -X POST http://localhost:8080/query/ask \
  -H "Content-Type: application/json" \
  -d '{"question": "What is the main topic?", "collection": "my_docs", "top_k": 5}'
```

## Docker Deployment

```bash
docker-compose up --build
```

Services:
- **API**: http://localhost:8080
- **Flower** (worker monitor): http://localhost:5555
- **ChromaDB**: http://localhost:8000

## Configuration

Key environment variables (see `.env.example`):

| Variable | Default | Description |
|----------|---------|-------------|
| `LLM_PROVIDER` | `openai` | `openai` or `anthropic` |
| `OPENAI_API_KEY` | — | Required for OpenAI |
| `ANTHROPIC_API_KEY` | — | Required for Anthropic |
| `LLM_MODEL` | `gpt-4o-mini` | LLM model name |
| `EMBEDDING_MODEL` | `text-embedding-3-small` | OpenAI embedding model |
| `VECTOR_STORE` | `chroma` | `chroma` or `faiss` |
| `CHUNK_SIZE` | `1000` | Characters per chunk |
| `CHUNK_OVERLAP` | `200` | Overlap between chunks |

## Running Tests

```bash
pytest tests/ -v
```

## Project Structure

```
distributed-rag-pipeline/
├── src/
│   ├── api/             # FastAPI app and route handlers
│   ├── ingestion/       # Document loading and chunking
│   ├── embedding/       # Vector embedding generation
│   ├── vector_store/    # ChromaDB and FAISS backends
│   ├── rag/             # Retriever and LLM answer generator
│   └── workers/         # Celery app and async tasks
├── config/              # Pydantic settings
├── tests/               # Pytest test suite
├── scripts/             # Setup helpers
├── docker-compose.yml
├── Dockerfile
└── requirements.txt
```

## Tech Stack

- **API**: FastAPI + Uvicorn
- **Task Queue**: Celery + Redis
- **Vector DB**: ChromaDB / FAISS
- **LLM**: OpenAI GPT-4o / Anthropic Claude
- **Embeddings**: OpenAI text-embedding-3-small
- **Document Parsing**: PyPDF, python-docx, LangChain
- **Monitoring**: Flower
- **Containerization**: Docker Compose
