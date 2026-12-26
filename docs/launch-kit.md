# Automated AI Labor — v1.1.0 Launch Kit

> Internal launch pack for owner review before publishing `v1.1.0`. Every technical claim below is verified against the repository codebase.

---

## 1. GitHub Release Notes Draft (`v1.1.0`)

**Tag:** `v1.1.0`  
**Title:** `v1.1.0 — Open-Source Packaging, Docker Ready, Bilingual Docs & CI`

```markdown
## What's New in v1.1.0

### Open-Source & Developer Experience
- **Working Docker Compose Setup**: Added `backend/Dockerfile` and `frontend/Dockerfile` and fixed `docker-compose.yml` so new users can launch both services with `docker compose up --build`.
- **Fixed Backend Dependency Manifest**: Added missing runtime dependencies (`sqlalchemy`, `python-multipart`, `openai`, `bcrypt`) to `backend/requirements.txt` and aligned `backend/.env.example` & `frontend/.env.example` with actual runtime env vars (`OPENAI_API_KEY`, `OPENAI_BASE_URL`, `DEFAULT_MODEL`, `SECRET_KEY`, `CORS_ORIGINS`, `NEXT_PUBLIC_API_URL`).
- **Portable Local Dev Launcher**: Removed hardcoded personal conda paths from `dev_manager.py` (now auto-detects `BACKEND_PYTHON`, `backend/venv`, or active interpreter) and ensured `start.sh` creates `logs/` automatically.
- **Security & Privacy Hardening**: Removed hardcoded internal LAN IPs from CORS config in `backend/main.py` (now configurable via `CORS_ORIGINS`), removed internal IDE/agent artifacts (`.agent/`, `AGENTS.md`, stray temp workspace files), and cleaned up hardcoded test placeholders.

### Documentation & Repository Infrastructure
- **Bilingual READMEs**: Standardized `README.md` (English) and added `README_CN.md` (Simplified Chinese) with real UI screenshots, LangGraph architecture diagram, comparison table, and verified 3-step Quick Start.
- **Repository Hygiene**: Organized verification scripts under `tests/` and archived historical engineering notes under `docs/archive/` and `docs/releases/`.
- **Community & CI Setup**: Added `CONTRIBUTING.md`, GitHub Issue templates (Bug Report & Feature Request), and a GitHub Actions CI workflow (`.github/workflows/ci.yml`) running Python syntax/sandbox checks and Next.js TypeScript + production build verification.

### Known Limitations (Contributions Welcome)
- `research_node` currently uses a simulated search fallback; pluggable Tavily / Brave / DuckDuckGo integration is next on the roadmap.
- `local_execution_node` executes generated Python scripts via local `subprocess` in an isolated `/tmp` directory with a 60s timeout — do not expose publicly without container sandboxing.
```

---

## 2. Overseas Community Posts

### Option A: Show HN (`news.ycombinator.com`)

**Title:** `Show HN: Automated AI Labor – LangGraph supervisor/executor workbench with SSE and local Python sandbox`

**Body:**
```text
Hi HN,

I built Automated AI Labor (AAL), a small open-source Next.js 16 + FastAPI + LangGraph workbench exploring a supervisor/executor loop with human checkpoints instead of plain multi-turn chat.

How the graph works (backend/agent/workflow.py):
1. supervisor_clarify turns a user goal into a structured TaskSpec (goal, deliverable type, requirements, acceptance criteria).
2. The graph pauses via interrupt_before=["human_interaction"] using MemorySaver so you can approve or inject extra constraints before execution.
3. executor runs either a research or code-generation path.
4. For code tasks, local_execution_node writes all generated files to a per-thread /tmp sandbox, runs the Python entry script with a 60s timeout, and appends stdout/stderr to the report.
5. supervisor_review scores the output on requirement coverage, logic correctness, and safety (0–10 each, requiring >=8 per axis and >=25/30) and loops back to the executor with explicit feedback (up to 3 rounds) if it fails.

Everything streams to the frontend over SSE (phase transitions, tokens, workbench versions, and token/cost totals). It works with any OpenAI-compatible API via OPENAI_BASE_URL + DEFAULT_MODEL, and runs with Docker Compose or local Python/Node.

Honest caveats in v1.1:
- Research search is currently stubbed in research_node (pluggable Tavily/DuckDuckGo is next).
- Local code execution uses subprocess in /tmp, so treat it as a local dev tool rather than a multi-tenant sandbox.

Repo: https://github.com/AIGoBig/AutomatedAILabor

Would love feedback on the LangGraph state/review loop design and what you'd want in a minimal self-hosted agent workbench.
```

---

### Option B: Reddit (`r/LangChain` / `r/LocalLLaMA`)

**Title:** `Open-sourced a LangGraph Supervisor → HITL → Local Python Sandbox → Review Loop Workbench (FastAPI + Next.js 16 + SSE)`

**Body:**
```markdown
I just cleaned up and packaged **Automated AI Labor (AAL)** for self-hosting (MIT licensed) and wanted to share the architecture with folks building stateful LangGraph apps.

**Repo:** https://github.com/AIGoBig/AutomatedAILabor

### What it does
Instead of a single prompt-response chat box, every task runs through a 5-step LangGraph `StateGraph`:

1. **Supervisor Clarify** → generates a structured `TaskSpec` (requirements + acceptance criteria).
2. **Human Checkpoint (`interrupt_before`)** → pauses the graph with `MemorySaver` so you can inspect the spec and send extra constraints via `/api/jobs/{id}/continue`.
3. **Executor** → generates either a research report or multi-file Python code.
4. **Local Execution Sandbox** → writes all generated files to a per-thread `/tmp` dir, executes Python with a 60s timeout, and feeds real `stdout`/`stderr` back into state.
5. **Supervisor Review Gate** → grades the result on 3 axes (Coverage, Correctness, Safety) and either approves or routes back to Executor with specific fix instructions (up to 3 revisions).

### Stack & Local Model Support
- **Backend:** FastAPI, LangGraph, SQLAlchemy (SQLite), `sse-starlette`
- **Frontend:** Next.js 16 (React 19), TailwindCSS v4, real-time SSE streaming + versioned output workbench + token/cost analytics
- **Model Providers:** Works with any OpenAI-compatible endpoint (`OPENAI_API_KEY` + `OPENAI_BASE_URL` + `DEFAULT_MODEL`), so you can point it at Ollama, vLLM, OpenRouter, DeepSeek, or OpenAI.

### Quick Start
```bash
git clone https://github.com/AIGoBig/AutomatedAILabor.git
cd AutomatedAILabor
cp backend/.env.example backend/.env
# set OPENAI_API_KEY (and optional OPENAI_BASE_URL / DEFAULT_MODEL)
docker compose up --build
```

**Current rough edges:** `research_node` still uses simulated search results (real Tavily/DuckDuckGo toggle is on the roadmap), and the Python sandbox is subprocess-based (meant for local use, not untrusted public hosting).

Happy to answer questions on handling `astream_events` + `interrupt_before` in FastAPI SSE!
```

---

## 3. 中文社区发布文案

### 渠道 A：V2EX（`/go/create` 创造节点）

**标题：** `开源了一个基于 LangGraph 的多智能体「结果交付」工作台：Supervisor 评审打回 + 本地 Python 沙箱试运行 + SSE 实时流`

**正文：**
```text
最近把之前折腾的一个全栈多智能体项目 Automated AI Labor (AAL) 整理成开源版本放出来了（MIT 协议），核心想法很简单：少在聊天框里反复当“人工胶水”，而是给一个目标，让多智能体按「需求拆解 → 人工确认 → 执行 → 沙箱跑通 → 评审验收」的闭环跑完再交付。

仓库地址：https://github.com/AIGoBig/AutomatedAILabor

目前已经跑通的链路（主要在 backend/agent/workflow.py）：
1. Supervisor Clarify：把一句话需求转成结构化 TaskSpec（目标、交付物类型、验收标准）
2. Human-in-the-Loop 断点：用 LangGraph 的 MemorySaver + interrupt_before 暂停，你可以在执行前追加约束条件或直接放行
3. Executor 执行：支持研究报告和编程两类任务，兼容任意 OpenAI 协议接口（改 OPENAI_BASE_URL 和 DEFAULT_MODEL 就能接 DeepSeek / OpenRouter / 本地 Ollama）
4. 本地 Python 沙箱：把生成的多文件代码写到隔离的 /tmp 目录实际运行（60s 超时），把真实的 stdout / stderr 回传给评审节点
5. Supervisor Review 质检：按需求覆盖度、逻辑正确性、安全合规三个维度打分，不达标自动带反馈打回 Executor 重做（最多 3 轮）

技术栈：Next.js 16 (React 19) + FastAPI + LangGraph + SQLite + SSE 实时流式推送（前端带阶段展示、多版本产物切换和 7 天 Token/成本统计）。

启动方式（Docker Compose 3 步跑通）：
  git clone https://github.com/AIGoBig/AutomatedAILabor.git
  cd AutomatedAILabor && cp backend/.env.example backend/.env
  # 填入 OPENAI_API_KEY 后：
  docker compose up --build

坦诚说目前还有两个半成品点：
- research_node 的联网搜索目前还是模拟数据（下一步接可插拔的 Tavily / DuckDuckGo）
- 本地沙箱用的是 subprocess，适合个人本机跑，不建议直接公网裸奔执行不可信代码

欢迎各位拍砖、提 Issue，也欢迎一起讨论 LangGraph `astream_events` 配合 `interrupt_before` 的最佳实践。
```

---

### 渠道 B：掘金 / 小红书技术分享口径

**标题备选：**
- 掘金：《用 LangGraph + Next.js 16 搭一个带「质检打回 + 本地沙箱」的多智能体工作台（开源可 3 分钟跑通）》
- 小红书：`把 AI 从聊天框升级成“会自检改 Bug 的员工”！我开源了一个 LangGraph 多智能体工作台`

**正文框架：**
```text
很多人用 AI 写代码、写调研报告时都有同一个痛点：
聊了 15 轮，AI 还是会漏需求；代码发出来一跑就报错，还得自己复制堆栈贴回去改。

所以我把自己的全栈实验项目 Automated AI Labor 开源了，用 LangGraph 搭了一套 5 步闭环：
1️⃣ 监督智能体拆需求：先把模糊想法写成带验收标准的 TaskSpec
2️⃣ 人工确认断点：执行前暂停，不满意随时补要求
3️⃣ 执行智能体干活：生成多文件代码或结构化报告
4️⃣ 本地沙箱实跑：不是只给代码块，而是真的在 /tmp 里运行 Python，拿到真实报错堆栈
5️⃣ 监督智能体打分验收：三维打分不达标，自动带着修改意见打回重做（最多 3 轮）

全过程通过 SSE 实时推到前端工作台，支持多版本产物对比和 Token 成本统计，也兼容任意 OpenAI 协议模型（OpenAI / DeepSeek / OpenRouter / 本地代理）。

三步就能在本机跑起来：
1. git clone + 复制 backend/.env.example 为 .env
2. 填好 OPENAI_API_KEY（可自定义 BASE_URL 和 DEFAULT_MODEL）
3. docker compose up --build → 打开 http://localhost:3000

GitHub 搜索：AIGoBig/AutomatedAILabor（MIT 开源）
下一步计划把联网搜索插件和容器级沙箱补齐，欢迎 Star 蹲更新，也欢迎评论区聊聊你最想让多智能体自动跑什么任务 👇
```

---

## 4. `AIGoBig/ai-services-dashboard` 补英文 `README.md` 的 3 项最关键建议

> 仅基于只读核查 `AIGoBig/ai-services-dashboard` 仓库元数据与现有中文 README 得出（未克隆仓库）。

1. **立刻对齐「英文入口 + 已有 4 张高质感截图」的转化漏斗**
   - 该仓库的 GitHub Description（`Unified macOS desktop dashboard for monitoring local AI services...`）与 9 个 Topics（`macos`、`electron`、`pm2`、`launchagent`、`ai-agents` 等）**本身已是英文**，海外开发者搜进来后如果首屏遇到全中文 README 会直接跳出。
   - 建议将现有中文版移至 `README_CN.md`，主 `README.md` 改为英文并在顶部加 `English | 简体中文` 切换；**务必把已有的 4 张截图（`docs/screenshots/*.png`）直接放在首屏介绍下方**，这是海外开发者给桌面工具点 Star 最强的转化钩子。

2. **明确补充 `setup.sh` 的「改动范围透明说明 + 卸载/回滚命令」**
   - 现有 `setup.sh` 会全局装 `pm2`、往 `~/.agents/` 写脚本、往 `/Applications/` 构建 App 并写入 macOS 登录项。
   - 海外 macOS / Hacker News / Reddit 开发者对一键 bash 脚本非常谨慎，英文 README 里如果不写清楚「`setup.sh` 具体改了哪些目录、如何手动运行而不改登录项、如何干净卸载」，会直接劝退相当一部分潜在 Star 与试用者。

3. **在首屏强化「Claude Code / Local AI Agent Ops」差异化定位与极简配置示例**
   - 英文定位别只停留在泛泛的 “process monitor”，建议第一段就点明：**A native macOS mission control for people running local AI stacks (Claude Code / QoderCLI sessions + Context usage + PM2 + LaunchAgent + Cron jobs + embedded local web UIs)**。
   - 同时放一段 10 行以内的 `config/services.json` 最小示例，让海外用户 10 秒看懂“只要改一个 JSON 就能把自己的 Ollama / OpenWebUI / ComfyUI / Claude Code 接进来”，无需先翻源码。
