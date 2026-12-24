<div align="center">

# Automated AI Labor (AAL)

**Turn AI from a chat tool into a supervised multi-agent workforce — specify a goal, review live execution, and accept verified results.**

English | [简体中文](README_CN.md)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![CI](https://github.com/AIGoBig/AutomatedAILabor/actions/workflows/ci.yml/badge.svg)](https://github.com/AIGoBig/AutomatedAILabor/actions/workflows/ci.yml)
![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-16-000000?logo=next.js&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)

</div>

---

**Automated AI Labor (AAL)** is an open-source full-stack platform exploring **Result-as-a-Service (RaaS)** with LangGraph. Instead of babysitting multi-turn prompts in a chat window, you submit a high-level goal and let a **Supervisor → Human-in-the-Loop → Executor → Sandbox → Quality Review** pipeline produce, test, and refine the deliverable with real-time Server-Sent Events (SSE) visibility.

## Visual Preview

| Landing Page | Mission Launcher |
| :---: | :---: |
| ![Landing Hero](docs/assets/landing-hero.png) | ![Mission Launcher](docs/assets/mission-launcher.png) |

> Want to add a recording of the live SSE Agent Topology & Workbench? See [docs/assets/README.md](docs/assets/README.md).

## Why Automated AI Labor?

| Dimension | Traditional Chat UI | Static Workflow Tools | Automated AI Labor (AAL) |
| :--- | :--- | :--- | :--- |
| **Interaction Unit** | Single-turn prompts & manual copy-paste | Pre-wired rigid DAGs | Goal-oriented `TaskSpec` with human checkpoints |
| **Quality Assurance** | User manually inspects and re-prompts | Fixed post-processing only | Dedicated **Supervisor Review** scoring loop with automatic rework (up to 3 rounds) |
| **Code Verification** | Static code blocks in markdown | External setup required | Isolated **Local Python Sandbox** executes multi-file output and feeds `stderr` back to the executor |
| **Observability** | Linear chat scrollback | Backend logs / opaque runs | Live **SSE streaming**, agent phase transitions, versioned workbench, and token/cost analytics |
| **Model Lock-in** | Tied to one vendor app | Connector-dependent | Any **OpenAI-compatible API** (OpenAI, OpenRouter, DeepSeek, local proxies, Ollama) |

## Architecture

The orchestration graph in [`backend/agent/workflow.py`](backend/agent/workflow.py) runs as a stateful LangGraph `StateGraph` with checkpointed human-in-the-loop interruption:

```mermaid
flowchart LR
    User([User Goal]) --> UI[Next.js 16 Dashboard]
    UI <-->|SSE Stream / REST| API[FastAPI Backend]
    API --> Clarify[Supervisor Clarify\nGenerates TaskSpec]
    Clarify --> HITL{Human Checkpoint\ninterrupt_before}
    HITL -->|Approve or Add Feedback| Exec[Executor Agent\nResearch or Code]
    Exec --> Sandbox[Local Execution Sandbox\nRuns Python in /tmp]
    Sandbox --> Review[Supervisor Review\n3-Axis Scoring Gate]
    Review -->|Rejected & revision < max| Exec
    Review -->|Approved| Output([Verified Deliverable])
    API --> DB[(SQLite / SQLAlchemy)]
```

### Key Capabilities

- **Structured Supervisor–Executor Loop** — `supervisor_clarify` converts free-form input into an explicit `TaskSpec`; `supervisor_review` scores Requirement Coverage, Logic Correctness, and Safety/Compliance before approving or triggering a revision cycle.
- **Human-in-the-Loop Checkpointing** — Uses LangGraph's `MemorySaver` with `interrupt_before=["human_interaction"]` so users can inspect the spec and inject supplementary instructions via `POST /api/jobs/{job_id}/continue`.
- **Isolated Multi-File Python Sandbox** — `local_execution_node` writes generated code blocks into a per-thread temp directory, runs the script with a 60s timeout, and appends `stdout`/`stderr` directly into the review context.
- **Real-Time SSE Workbench & Analytics** — Streams phase events, live tokens, intermediate workbench versions, retry/cancel controls, and 7-day token/cost statistics.

## Quick Start

### Option 1: Docker Compose (Recommended — 3 Steps)

**1. Clone and configure environment variables**

```bash
git clone https://github.com/AIGoBig/AutomatedAILabor.git
cd AutomatedAILabor
cp backend/.env.example backend/.env
```

Edit `backend/.env` and set your `OPENAI_API_KEY` (plus `OPENAI_BASE_URL` and `DEFAULT_MODEL` if using OpenRouter, DeepSeek, or another OpenAI-compatible endpoint).

**2. Build and start both services**

```bash
docker compose up --build
```

**3. Open the app**

- Web Dashboard: http://localhost:3000
- Backend API & Swagger Docs: http://localhost:8000/docs

---

### Option 2: Local Development (Without Docker)

**Prerequisites:** Python 3.11+ and Node.js 20+.

**1. Start the FastAPI backend**

```bash
cd backend
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
# Edit backend/.env with your OPENAI_API_KEY (and optional OPENAI_BASE_URL / DEFAULT_MODEL)
uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```

**2. Start the Next.js frontend (in a second terminal)**

```bash
cd frontend
npm install
cp .env.example .env.local
npm run dev
```

**3. Launch your first mission**

Open http://localhost:3000/start, pick a workflow scenario (Research or Code), and watch the Supervisor–Executor pipeline stream live.

> **Tip:** Once `backend/venv` and `frontend/node_modules` are installed, you can also run both services together with `bash start.sh` (powered by `dev_manager.py`).

## Configuration Reference

| File | Variable | Required | Default | Description |
| :--- | :--- | :---: | :--- | :--- |
| `backend/.env` | `OPENAI_API_KEY` | Yes | — | OpenAI or OpenAI-compatible API key |
| `backend/.env` | `OPENAI_BASE_URL` | No | OpenAI default | Custom base URL for compatible providers |
| `backend/.env` | `DEFAULT_MODEL` | No | `gpt-4o-mini` | Default LLM model for Supervisor & Executor |
| `backend/.env` | `SECRET_KEY` | Prod | dev fallback | Secret key used for JWT signing |
| `backend/.env` | `CORS_ORIGINS` | No | localhost:3000/8000 | Comma-separated additional allowed CORS origins |
| `frontend/.env.local` | `NEXT_PUBLIC_API_URL` | Yes | `http://localhost:8000` | Backend API URL reachable by the browser |

## Project Structure

```text
AutomatedAILabor/
├── backend/                   # FastAPI + LangGraph orchestration service
│   ├── agent/
│   │   ├── nodes/             # supervisor, research, generate, code, local_execution
│   │   ├── state.py           # Shared AgentState TypedDict
│   │   └── workflow.py        # LangGraph StateGraph & checkpointing
│   ├── main.py                # REST & SSE streaming API
│   ├── auth.py                # JWT & bcrypt authentication
│   ├── database.py            # SQLite / SQLAlchemy setup
│   ├── models.py              # User & Job ORM models
│   ├── Dockerfile
│   ├── .env.example
│   └── requirements.txt
├── frontend/                  # Next.js 16 (App Router) + React 19 + TailwindCSS v4
│   ├── app/                   # Landing page, mission launcher, SSE workbench, analytics
│   ├── components/            # AgentTopologyMap, AppShell, Hero, Pricing, UI primitives
│   ├── lib/                   # API client & useAgentStream SSE hook
│   ├── Dockerfile
│   └── .env.example
├── tests/                     # Sandbox verification & manual connectivity scripts
├── docs/                      # Architecture, PRD, assets, release notes, launch kit
├── docker-compose.yml         # Full-stack container orchestration
├── dev_manager.py             # Local dual-service process supervisor
├── start.sh                   # Convenience launcher for local development
└── CONTRIBUTING.md
```

## Roadmap

- [x] Stateful Supervisor → Human Checkpoint → Executor → Sandbox → Review LangGraph loop
- [x] Real-time SSE streaming dashboard with agent phase transitions & versioned workbench
- [x] Multi-file local Python sandbox execution with automatic error-feedback loop
- [x] Token usage & cost analytics dashboard
- [ ] Pluggable real web search backends (Tavily / Brave / DuckDuckGo toggle in `research_node`)
- [ ] Containerized / Docker-backed code sandbox for untrusted code execution
- [ ] GitHub Issue → Pull Request automated coding worker
- [ ] Persistent PostgreSQL + LangGraph PostgresSaver checkpointer for multi-instance deployment

## Contributing

Contributions, bug reports, and feature ideas are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a Pull Request, or file an issue using our [Bug Report](.github/ISSUE_TEMPLATE/bug_report.md) / [Feature Request](.github/ISSUE_TEMPLATE/feature_request.md) templates.

## License

Released under the [MIT License](LICENSE).
