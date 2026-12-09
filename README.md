# BrochureIQ: Car Brochure RAG Assistant

Upload official car brochure PDFs, then ask questions about specs, features and variants, or compare cars side by side. Every answer points to the brochure and page it came from.

Instead of flipping through 30-page PDFs, you ask "How much boot space does the Venue have?" or "Compare the power and torque of the Xpres petrol and the Punch petrol", and check the cited page.

## Features

- **Answers grounded in the brochure**: the model is told to use only the retrieved brochure text, and to say so when the brochures don't contain the answer.
- **Page-level citations**: each answer lists the brochures and pages it used, and every brochure gets its own colour in the chat.
- **Compare cars and variants**: attach up to 5 brochures to one chat and ask across all of them.
- **Tables that survive**: spec tables and feature matrices are extracted as Markdown, so rows and columns stay together. The PDF loader was chosen by measurement (see Results).
- **Follow-up questions**: "and its mileage?" is rewritten into a standalone question before searching.
- **Streaming chat app**: sign up and log in, saved chats, stop and retry, a reusable brochure library, dark mode.

## How it works

```
Upload   PDF ──► pdfplumber (text + tables as Markdown, per page)
             ──► split into 1500-char chunks (150 overlap)
             ──► Gemini embeddings ──► Qdrant (each chunk tagged with its brochure)

Ask      question ──► rewrite follow-up (only if there is chat history)
                 ──► top 5 chunks, searched only in this chat's brochures
                 ──► numbered context [1] [2] ... ──► Gemini ──► answer citing [n]
                 ──► markers stripped, mapped to brochure + page, streamed to the UI
```

Users, chats, messages and the brochure list live in MySQL. Chunks and embeddings live in Qdrant. The full request flow and where to make each kind of change is in [ARCHITECTURE.md](ARCHITECTURE.md).

## Results

The PDF loader decides whether a table value reaches the index at all, so it was evaluated first. Six loaders were scored on 65 facts read by hand off 5 real brochures (spec values, multi-engine rows, feature matrices, prose):

| Loader | Score | Value recall | Row integrity | Speed (s / page) |
|---|---|---|---|---|
| **pdfplumber (used)** | **0.98** | 100% | 96% | 0.05 |
| pdfplumber, tables deduplicated | 0.96 | 100% | 93% | 0.05 |
| pdfplumber, text only | 0.93 | 100% | 89% | 0.05 |
| PyMuPDF4LLM | 0.92 | 98% | 89% | 0.43 |
| Docling | 0.85 | 100% | 74% | 2.65 |
| Unstructured | 0.59 | 85% | 37% | 4.66 |

Score = 0.2 × text recall + 0.3 × value recall + 0.5 × row integrity. "Row integrity" means a row label and its values stay on one line. Full report with a fact-by-fact grid: [document loader report](backend/evals/document_loader/results/report.md).

The repo also has evals for retrieval, generation, the full RAG pipeline, answer correctness and completeness, built on [DeepEval](https://deepeval.com) with 64 hand-labelled questions. How they work: [backend/evals/README.md](backend/evals/README.md).

## Tech stack

**Backend:** Python · FastAPI · LangChain · Qdrant · MySQL (SQLAlchemy, Alembic) · pdfplumber
**Models:** Google Gemini (`gemini-embedding-2` for embeddings, `gemini-3.5-flash-lite` for answers)
**Frontend:** React 19 · Vite · Tailwind CSS · React Router
**Evals:** DeepEval · Docling · PyMuPDF4LLM · Unstructured

## Quick start

You need Python 3.14, Node.js, a MySQL server and a [Gemini API key](https://aistudio.google.com/apikey). Qdrant runs inside the backend process by default, so no Docker is needed.

**1. Backend**

```bash
cd backend
python -m venv .venv
.venv\Scripts\activate           # macOS/Linux: source .venv/bin/activate
python -m pip install -r src/requirements.txt
cp .env.sample .env              # Windows PowerShell: Copy-Item .env.sample .env
```

Fill in `backend/.env` (see Configuration), then create the database and start the API:

```bash
cd src
python -m scripts.init_db
python -m alembic upgrade head
python -m uvicorn app.main:app --reload --port 8000
```

Health check at http://localhost:8000/health, API docs at http://localhost:8000/docs. Run a single process (no `--workers`): in-process Qdrant allows only one process to open its data folder.

**2. Frontend** (second terminal)

```bash
cd frontend
npm install
npm run dev
```

Open the URL Vite prints (http://localhost:5173 by default). In dev the UI reaches the API through Vite's `/api` proxy; set `VITE_API_BASE_URL` in `frontend/.env` to point it elsewhere.

On Windows, `python -m <tool>` is used instead of `uvicorn` or `alembic` directly because Smart App Control can block the unsigned launchers pip creates.

## Configuration

Environment variables in `backend/.env`:

| Variable | Required | What it does |
|---|---|---|
| `GOOGLE_API_KEY` | yes | Gemini API key |
| `DATABASE_URL` | yes | e.g. `mysql+aiomysql://USER:PASSWORD@localhost:3306/specsense` |
| `QDRANT_URL` | no | Empty runs Qdrant in-process (data in `backend/.data/qdrant`). Set to `http://localhost:6333` to use a server |
| `QDRANT_PATH` | no | Where in-process Qdrant stores data |

To use a standalone Qdrant server, run `docker compose up -d` and set `QDRANT_URL`. Chunks in one store are not visible from the other, so re-upload brochures after switching.

Models, chunk size, number of retrieved chunks (5), and limits (5 PDFs per chat, 20 MB per file) are in `backend/src/app/core/config.py`.

## Project structure

```
backend/
├── src/app/
│   ├── routes/     HTTP endpoints: /auth, /chats, /documents
│   ├── services/   business rules (limits, ownership)
│   ├── rag/        indexing.py (PDF -> chunks -> Qdrant), retrieval.py (question -> answer)
│   ├── db/         SQLAlchemy models and session
│   └── core/       settings and errors
├── src/alembic/    database migrations
├── evals/          offline evaluations, one folder per pipeline component
└── goldens/        hand-labelled questions and facts for the evals
frontend/src/       pages, components (auth, chat, sidebar, settings), hooks, api
docker-compose.yml  optional standalone Qdrant
```

## Limitations and roadmap

- Search is vector-only (top 5 chunks). There is no keyword search or reranking yet, so questions that name two cars can pull chunks from the wrong one.
- Only text-based PDFs are supported. There is no OCR, so a scanned brochure with no text layer can't be indexed.
- Full-run scores for the retrieval, generation and end-to-end evals are not published yet. The committed reports are small test runs.
- No automated tests for the API or UI yet.
- Not deployed. It is set up for local use (MySQL server and a Gemini key needed).
