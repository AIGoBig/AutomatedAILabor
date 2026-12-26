# Contributing to Automated AI Labor

Thank you for your interest in contributing to **Automated AI Labor (AAL)**!

## Getting Started

1. **Fork and clone** the repository:
   ```bash
   git clone https://github.com/<your-username>/AutomatedAILabor.git
   cd AutomatedAILabor
   ```
2. **Set up the backend** (Python 3.11+):
   ```bash
   cd backend
   python3 -m venv venv
   source venv/bin/activate
   pip install -r requirements.txt
   cp .env.example .env
   ```
3. **Set up the frontend** (Node.js 20+):
   ```bash
   cd frontend
   npm install
   cp .env.example .env.local
   ```

## Local Verification Before Opening a PR

Please run these checks before pushing your branch:

```bash
# Backend syntax & sandbox test
python3 -m py_compile backend/main.py backend/auth.py backend/database.py backend/models.py backend/agent/state.py backend/agent/workflow.py backend/agent/nodes/*.py
python3 tests/verify_multifile.py

# Frontend typecheck & production build
cd frontend
npx tsc --noEmit
npm run build
```

## Pull Request Guidelines

- Create a focused branch from `main` (e.g. `feat/tavily-search`, `fix/sse-reconnect`, `docs/docker-guide`).
- Keep PRs small and scoped to one logical change.
- **Never commit secrets**, `.env` files, local SQLite databases (`*.db`), personal paths, or internal hostnames/IPs.
- Update `README.md` / `README_CN.md` if your change alters setup steps, environment variables, or user-facing behavior.
- Describe **what changed**, **why**, and **how you verified it** in the PR description.

## Reporting Issues

- For bugs, use the [Bug Report template](.github/ISSUE_TEMPLATE/bug_report.md) and include OS, Python/Node versions, and reproduction steps.
- For new features or workflow ideas, use the [Feature Request template](.github/ISSUE_TEMPLATE/feature_request.md).
