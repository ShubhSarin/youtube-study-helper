# YouTube Study Helper

[![Python](https://img.shields.io/badge/Python-3.11+-blue.svg)](https://www.python.org/)
[![React](https://img.shields.io/badge/React-19-61DAFB.svg)](https://react.dev/)
[![FastAPI](https://img.shields.io/badge/FastAPI-latest-009688.svg)](https://fastapi.tiangolo.com/)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

Turn YouTube videos and playlists into study material. Paste a video or playlist URL to generate chapter-wise notes, flashcards, and quizzes, then ask questions over the full transcript set with retrieval-augmented generation (RAG).

**[Try it live → yt-helper.shubhsareen.com](https://yt-helper.shubhsareen.com)**

## Features

- **Video and playlist ingestion** — process a single lecture or expand a full playlist into per-video transcripts.
- **Study material generation** — chapter-wise notes, concise Q&A flashcards for active recall, and 5-question multiple-choice quizzes per video.
- **RAG-powered Q&A** — ask questions across all processed videos. Answers are grounded in retrieved transcript excerpts, not summaries.
- **Reliable transcripts via Supadata** — transcript retrieval that works in local and hosted/cloud deployments.
- **Multi-provider LLM support** — use OpenRouter (OpenAI-compatible) when `OPENROUTER_API_KEY` is set, otherwise fall back to Google Gemini.
- **Production web app** — React + Vite + Tailwind SPA served by FastAPI. No Streamlit dependency.
- **Docker-ready** — multi-stage build (Node build, then FastAPI serves the static SPA) suitable for Azure Container Apps or any container host.

## Architecture

![YouTube Study Helper architecture](diagrams/youtube-helper.architecture.visual-check.2048x1320.dark.png)

An interactive version of the same diagram is checked in at [`diagrams/youtube-helper.architecture.html`](diagrams/youtube-helper.architecture.html), with the source graph in [`diagrams/youtube-helper.architecture.json`](diagrams/youtube-helper.architecture.json). The Mermaid flow below reflects the current FastAPI + React implementation.

```mermaid
flowchart LR
    A[YouTube URL] --> B{Playlist?}
    B -->|Yes| C[Expand playlist: yt-dlp]
    B -->|No| D[Parse video ID]
    C --> E[Supadata Transcript API]
    D --> E
    E --> F[Per-video transcript store]
    F --> G[Notes / Flashcards / Quiz via LLM]
    F --> H[Chunk + embed transcripts]
    H --> I[In-memory vector index]
    I --> J[RAG Q&A: cosine retrieval]
    J --> K[LLM generates grounded answer]
```

Request path at runtime:

1. React SPA (`web/src/App.tsx`) calls the FastAPI backend (`api/main.py`).
2. `core/youtube_utils.py` and `core/playlist.py` resolve the URL to video IDs.
3. `core/transcript.py` fetches transcripts from Supadata, per video, with isolated failures.
4. `core/summarizer.py`, `core/flashcards.py`, and `core/quiz.py` generate study material through `core/llm.py`.
5. `core/rag.py` chunks transcripts, caches chunk embeddings, retrieves by cosine similarity, and generates answers through `core/llm.py`.

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 19, Vite, TypeScript, Tailwind CSS |
| Backend | FastAPI, Uvicorn, Pydantic |
| Generation / Embeddings | Google Gemini or OpenRouter (OpenAI-compatible), configured via environment |
| Transcripts | Supadata Transcript API |
| Playlist / metadata | yt-dlp |
| Deployment | Docker multi-stage build, Azure Container Apps |

## Prerequisites

- Python 3.11+
- Node.js 18+ (22 used in Docker build) for the frontend
- A Supadata API key (required at startup for transcript retrieval)
- Either an OpenRouter API key or a Google Gemini API key for generation and embeddings

## Quick Start

```bash
# Clone
git clone https://github.com/ShubhSarin/youtube-study-helper.git
cd youtube-study-helper

# Backend
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt

# Frontend (production build, served by FastAPI)
cd web && npm install && npm run build && cd ..

# Configure
cp .env.example .env
# Edit .env and fill in your API keys

# Run — serves the API and the built UI at http://localhost:8000
uvicorn api.main:app --reload --port 8000
```

### Development mode (frontend hot reload)

```bash
# Terminal 1 — API
uvicorn api.main:app --reload --port 8000

# Terminal 2 — Vite dev server (/api proxied to :8000)
cd web && npm run dev
```

## Configuration

Copy `.env.example` to `.env`. If `OPENROUTER_API_KEY` is set, the app uses OpenRouter with an OpenAI-compatible client; otherwise it falls back to the Google Gemini SDK.

| Variable | Description | Required |
|---|---|---|
| `SUPADATA_API_KEY` | Supadata API key for transcript extraction | Yes |
| `OPENROUTER_API_KEY` | OpenRouter API key (selects the OpenRouter path when set) | One of OpenRouter / Google |
| `OPENROUTER_BASE_URL` | OpenRouter base URL (default: `https://openrouter.ai/api/v1`) | No |
| `OPENROUTER_MODEL_NAME` | Chat model (default: `xiaomi/mimo-v2.5`) | No |
| `OPENROUTER_EMBEDDING_MODEL_NAME` | Embedding model (default: `openai/text-embedding-3-small`) | No |
| `GOOGLE_API_KEY` | Google Gemini API key (used when `OPENROUTER_API_KEY` is empty) | One of OpenRouter / Google |
| `GENERATION_MODEL_NAME` | Gemini generation model (default: `gemma-4-31b-it`) | No |
| `EMBEDDING_MODEL_NAME` | Gemini embedding model (default: `models/gemini-embedding-001`) | No |
| `YOUTUBE_COOKIES_CONTENT` | Multiline cookie text, only needed for metadata flows that still rely on yt-dlp | No |

## API Reference

Base URL (local): `http://localhost:8000`. The built SPA is served from the same origin in production.

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/health` | Health check |
| `GET` | `/api/session` | Resolve or create the caller's session (bound server-side by client IP) |
| `POST` | `/api/process` | Ingest a YouTube video or playlist URL (`{ "url": "..." }`) |
| `POST` | `/api/generate` | Generate `summary`, `flashcards`, or `quiz` for a processed video |
| `POST` | `/api/ask` | Ask a question over all ingested transcripts (`{ "question": "..." }`) |
| `POST` | `/api/release` | Release the caller's session |

Sessions: one active session per client IP, expiring after one hour of inactivity. Session IDs are assigned and resolved server-side; client-supplied IDs are not trusted. Transcript failures are isolated per video — successful videos remain usable and failures are reported alongside results.

## Usage

1. Paste a YouTube video or playlist URL.
2. Select Process and wait for transcript ingestion to finish.
3. Open any processed video to generate notes, flashcards, or a quiz.
4. Use chat to ask questions across all ingested transcripts.

## Project Structure

```
.
├── api/
│   └── main.py             # FastAPI app: REST endpoints, per-IP session state, SPA serving
├── core/
│   ├── youtube_utils.py    # URL parsing and video metadata helpers
│   ├── playlist.py         # Playlist expansion
│   ├── transcript.py       # Supadata transcript retrieval and batch ingestion
│   ├── summarizer.py       # Notes generation
│   ├── flashcards.py       # Flashcard generation
│   ├── quiz.py             # Quiz generation
│   ├── rag.py              # Chunking, embedding cache, retrieval, answer generation
│   ├── llm.py              # Generation and embedding clients (Gemini / OpenRouter)
│   ├── process.py          # Non-UI processing flow for video and playlist URLs
│   └── env_utils.py        # Repo-local .env loader (no python-dotenv dependency)
├── web/
│   ├── src/App.tsx         # SPA: URL input, video cards, generation tabs, RAG chat
│   ├── src/api.ts          # Typed fetch client for the backend
│   └── vite.config.ts      # Dev proxy: /api -> :8000
├── agents/
│   └── agent.py            # ADK agent definitions (experimental, not on the live app path)
├── diagrams/
│   ├── youtube-helper.architecture.html                          # Interactive architecture diagram
│   ├── youtube-helper.architecture.json                          # Diagram source
│   └── youtube-helper.architecture.visual-check.2048x1320.*.png  # Exported screenshots
├── Dockerfile              # Multi-stage build: Node frontend -> Python backend
├── DEPLOY.md               # Azure Container Apps deployment guide
├── .env.example            # Environment variable template
├── requirements.txt        # Python dependencies
└── transcript_extractor.py # Compatibility shim around the transcript backend
```

## Docker Deployment

```bash
docker build -t youtube-study-helper .
docker run -p 8000:8000 --env-file .env youtube-study-helper
# UI + API at http://localhost:8000
```

For Azure Container Apps, see [DEPLOY.md](DEPLOY.md).

## Operational Notes

- The app fails fast at startup if `SUPADATA_API_KEY` is missing.
- RAG chunk embeddings are cached by transcript snapshot to avoid re-embedding on every question.
- A single bad video does not abort playlist ingestion; errors are surfaced per video.
- The `agents/` directory is experimental and kept for consistency. The live path is FastAPI plus `core/`.

## License

MIT — use, modify, and share.
