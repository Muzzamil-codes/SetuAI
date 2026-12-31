# SetuAI

A self-hosted AI workbench for document work. Models run locally through [Ollama](https://ollama.com), so documents stay on your own machine. Built by a student team for Smart India Hackathon 2026.

## What it does

- **Answers questions from operating procedures** using retrieval-augmented generation with ChromaDB.
- **Drafts documents** and exports Word, Excel and PowerPoint files.
- **Reads images and scanned pages** with a local vision model.
- **Generates code** and runs it in a Podman or Docker sandbox to check it.
- **Checks calculations** with SymPy.

## Structure

| Folder | Purpose |
|---|---|
| `frontend/` | Next.js web interface |
| `backend/` | FastAPI gateway, WebSocket updates, SQLite task store |
| `orchestrator/` | Agent workflow, model registry, vision pipeline |
| `grounding/` | ChromaDB vector store and Kuzu graph store |
| `verification/` | Code sandbox and numeric checks |
| `artifact_factory/` | Word, Excel, PowerPoint and chart builders |
| `data/sops/` | Sample operating procedures |

## Run it locally

You need Python 3.11 (the version tested), Node.js 20+ and Ollama. Podman or Docker is needed for sandboxed code execution.

Models are listed in `orchestrator/models_registry/models.json`. For example:

```bash
ollama pull qwen3:4b
ollama pull qwen2.5-coder:7b
ollama pull deepseek-r1:8b
ollama pull qwen2.5vl:7b
```

Start the backend from the project root:

```bash
python3.11 -m venv .venv
source .venv/bin/activate
pip install -r backend/requirements.txt
pip install "tokenizers<0.22" chromadb kuzu sympy pymupdf python-pptx matplotlib pytest pytest-asyncio
python -m grounding.vector_store.ingest
uvicorn backend.gateway.main:app --port 8000
```

Start the frontend in a second terminal:

```bash
cd frontend
npm install
npm run dev
```

Then open http://localhost:3000.

## Tests

```bash
python -m pytest tests -o asyncio_mode=auto
```

Some tests need Ollama running with the models above.
