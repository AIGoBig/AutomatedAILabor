# Visual Assets

Screenshots captured from the real Next.js frontend build:

- `landing-hero.png` — Landing page (`/`)
- `mission-launcher.png` — Mission creation & scenario selector (`/start`)

## Adding a Live Streaming Workbench Recording (Recommended)

Once you have a valid `OPENAI_API_KEY` configured in `backend/.env`:

1. Start both backend (`uvicorn main:app --port 8000`) and frontend (`npm run dev`).
2. Launch a short Python coding task from `/start` so the SSE stream shows `supervisor_clarify` → `human_interaction` → `executor` → `local_execution` → `supervisor_review`.
3. Capture a 10–15 second GIF (or crisp 1440×900 PNG) of `/dashboard/<job_id>` showing the Agent Topology Map + side-by-side output workbench, save it as `docs/assets/workbench-demo.gif` (or `.png`), and link it in `README.md` and `README_CN.md`.
