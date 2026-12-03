# Document Intelligence Platform

A Python-based Retrieval-Augmented Generation (RAG) application for ingesting documents, retrieving relevant information, and generating answers grounded in document content.

The project uses a modular FastAPI backend, Qdrant for vector storage, local LLM inference through Ollama, and a lightweight HTML/CSS/JavaScript frontend.

## Overview

The application follows a RAG workflow:

1. Upload and parse documents.
2. Split documents into chunks.
3. Generate embeddings and index the chunks.
4. Retrieve relevant context for a user query.
5. Generate an answer using the retrieved context.
6. Return the answer with source references.

## Features

| Area | Capabilities |
|---|---|
| Document ingestion | PDF, DOCX, TXT, Markdown |
| Chunking | Fixed, recursive, semantic, parent-child |
| Embeddings | Sentence-Transformers |
| Vector storage | Qdrant |
| Retrieval | Dense, BM25, hybrid retrieval |
| Ranking | Cross-encoder reranking |
| Generation | Ollama |
| Responses | Streaming and source citations |
| Interface | HTML, CSS, vanilla JavaScript |
| Evaluation | RAG quality metrics |

## Architecture

```text
User Query
    |
    v
Query Processing
    |
    +-------------------+
    |                   |
    v                   v
Dense Retrieval     BM25 Retrieval
    |                   |
    +---------+---------+
              |
              v
       Hybrid Retrieval
         (RRF Fusion)
              |
              v
      Cross-Encoder Reranking
              |
              v
       Context Construction
              |
              v
          Ollama LLM
              |
              v
    Answer with Citations
```

## Technology Stack

| Category | Technology |
|---|---|
| Language | Python 3.11+ |
| Backend | FastAPI |
| Frontend | HTML, CSS, JavaScript |
| Embeddings | Sentence-Transformers |
| Vector database | Qdrant |
| Sparse retrieval | BM25 |
| Reranking | Cross-encoder |
| LLM serving | Ollama |
| Evaluation | RAGAS |
| Testing | Pytest |
| Deployment | Docker Compose |

## Getting Started

### Prerequisites

- Python 3.11+
- Git
- Docker and Docker Compose for containerized setup
- Ollama for local model inference, where required

### 1. Clone the repository

```bash
git clone https://github.com/Rishi192004/document-intelligence-platform.git
cd document-intelligence-platform
```

### 2. Create a virtual environment

**Windows PowerShell**

```powershell
python -m venv .venv
.\\.venv\\Scripts\\Activate.ps1
```

**macOS / Linux**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
pip install -r requirements-dev.txt
```

### 4. Configure environment variables

If `.env.example` exists:

```powershell
Copy-Item .env.example .env
```

Update the configuration for your local environment.

### 5. Start the application

Using Docker Compose, if configured:

```bash
docker-compose up --build
```

Or start the API locally:

```bash
uvicorn app.main:app --host 0.0.0.0 --port 8000
```

API documentation: http://localhost:8000/docs

### 6. Run the frontend

```bash
cd frontend
python -m http.server 3000
```

Open http://localhost:3000.

## Testing

Run unit tests:

```bash
pytest tests/unit/ -v
```

Run the full test suite:

```bash
pytest -v
```

Run with coverage:

```bash
pytest --cov=app --cov-report=html
```

Some integration tests may require Qdrant and Ollama.

## RAG Evaluation

The evaluation workflow is intended to measure:

- **Faithfulness:** Whether answers are supported by retrieved context.
- **Answer relevancy:** Whether answers address the question.
- **Context precision:** Whether retrieved chunks are relevant.
- **Context recall:** Whether the retrieval step finds the necessary information.

If the evaluation script and dataset are available:

```bash
python scripts/evaluate.py --dataset data/evaluation/eval_dataset.json
```

## Repository Structure

```text
document-intelligence-platform/
├── app/
│   ├── api/
│   ├── core/
│   ├── ingestion/
│   ├── embeddings/
│   ├── vectordb/
│   ├── retrieval/
│   ├── reranking/
│   ├── generation/
│   ├── pipeline/
│   ├── evaluation/
│   └── services/
├── data/
├── docs/
├── frontend/
├── tests/
├── requirements.txt
├── requirements-dev.txt
└── pyproject.toml
```

## Roadmap

Potential improvements:

- Compare embedding models and chunking strategies.
- Benchmark retrieval quality.
- Improve hybrid retrieval and reranking.
- Build repeatable RAG evaluation datasets and reports.
- Experiment with LoRA fine-tuning and compare it with prompting and RAG.

## Acknowledgements

Built using open-source tools including FastAPI, Qdrant, Sentence-Transformers, Ollama, and RAGAS.

## License

See the [LICENSE](LICENSE) file for applicable terms.
