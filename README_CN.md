<div align="center">

# Automated AI Labor (AAL)

**把 AI 从「对话工具」升级为「受监督的多智能体员工」——给出目标、实时观测执行与沙箱验证、只验收达标成果。**

[English](README.md) | 简体中文

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![CI](https://github.com/AIGoBig/AutomatedAILabor/actions/workflows/ci.yml/badge.svg)](https://github.com/AIGoBig/AutomatedAILabor/actions/workflows/ci.yml)
![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-16-000000?logo=next.js&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)

</div>

---

**Automated AI Labor (AAL)** 是一个基于 LangGraph 的开源全栈多智能体协作平台，探索 **Result-as-a-Service（RaaS，结果即服务）** 范式。用户不再需要在聊天框里反复追问和复制粘贴，只需提交目标，由 **监督澄清 → 人工确认断点 → 执行生产 → 本地沙箱试运行 → 量化质量评审** 组成的闭环流水线自动完成并打磨交付物，全过程通过 SSE 实时透明呈现。

## 界面预览

| 首页 Hero | 任务发起工作台 |
| :---: | :---: |
| ![首页 Hero](docs/assets/landing-hero.png) | ![任务发起工作台](docs/assets/mission-launcher.png) |

> 如需补充实时 SSE 多智能体拓扑与产物工作台的运行录屏/截图，请参见 [docs/assets/README.md](docs/assets/README.md)。

## 为什么选择 Automated AI Labor？

| 对比维度 | 传统 Chat UI | 静态 Workflow 工具 | Automated AI Labor (AAL) |
| :--- | :--- | :--- | :--- |
| **交互粒度** | 单轮问答、人工搬运上下文 | 预先编排的固定节点流 | 目标驱动的 `TaskSpec` + 可干预人工断点 |
| **质量保障** | 靠用户肉眼检查并反复重问 | 仅支持固定后处理规则 | 独立 **Supervisor 评审节点** 三维打分，不达标自动打回重做（最多 3 轮） |
| **代码验证** | 仅停留在 Markdown 静态代码块 | 通常需额外配置外部执行器 | 内置 **本地 Python 沙箱** 自动落盘运行多文件脚本，报错堆栈直接回传修复 |
| **过程透明度** | 线性长对话难以回溯阶段 | 黑盒执行或仅看后台日志 | **SSE 实时流式推送**、阶段高亮、多版本产物工作台与 Token/成本统计 |
| **模型生态** | 绑定单一厂商客户端 | 受限于特定插件连接器 | 兼容任意 **OpenAI 协议接口**（OpenAI、OpenRouter、DeepSeek、本地代理、Ollama） |

## 系统架构

核心编排位于 [`backend/agent/workflow.py`](backend/agent/workflow.py)，基于 LangGraph `StateGraph` 与 `MemorySaver` 实现带断点恢复的有状态循环工作流：

```mermaid
flowchart LR
    User([用户目标]) --> UI[Next.js 16 控制台]
    UI <-->|SSE 流 / REST API| API[FastAPI 后端]
    API --> Clarify[Supervisor 澄清节点\n生成结构化 TaskSpec]
    Clarify --> HITL{人工确认断点\ninterrupt_before}
    HITL -->|确认或追加补充要求| Exec[Executor 执行节点\n研究 / 编程]
    Exec --> Sandbox[本地沙箱执行节点\n/tmp 隔离运行 Python]
    Sandbox --> Review[Supervisor 质量评审\n三维打分准入门槛]
    Review -->|未通过且未达上限| Exec
    Review -->|评审通过| Output([验收交付物])
    API --> DB[(SQLite / SQLAlchemy)]
```

### 核心特性

- **监督—执行质量闭环**：`supervisor_clarify` 先将模糊需求转化为结构化 `TaskSpec`；`supervisor_review` 从「需求覆盖度、逻辑正确性、安全与合规」三个维度量化打分，未达标自动附带修改意见打回重做。
- **人机协同断点（Human-in-the-Loop）**：利用 LangGraph `interrupt_before=["human_interaction"]` 在执行前暂停，支持用户通过 `POST /api/jobs/{job_id}/continue` 注入补充约束或直接放行。
- **多文件 Python 沙箱试运行**：`local_execution_node` 按会话 `thread_id` 在临时目录写入全部生成文件并执行（60 秒超时保护），将真实 `stdout` / `stderr` 追加进评审上下文。
- **SSE 实时工作台与消耗分析**：前端实时渲染阶段切换、流式 Token、产物迭代版本（v1 → v2 → v3）以及近 7 天 Token 与成本趋势。

## 快速开始

### 方式一：Docker Compose 一键启动（推荐，3 步跑通）

**1. 克隆仓库并准备环境变量**

```bash
git clone https://github.com/AIGoBig/AutomatedAILabor.git
cd AutomatedAILabor
cp backend/.env.example backend/.env
```

编辑 `backend/.env`，填入你的 `OPENAI_API_KEY`（如使用 OpenRouter、DeepSeek、本地中转或其他 OpenAI 兼容服务，同时配置 `OPENAI_BASE_URL` 和 `DEFAULT_MODEL`）。

**2. 构建并启动前后端服务**

```bash
docker compose up --build
```

**3. 访问控制台**

- 前端界面：http://localhost:3000
- 后端接口与 Swagger 文档：http://localhost:8000/docs

---

### 方式二：本地开发启动（不依赖 Docker）

**前置条件**：Python 3.11+、Node.js 20+。

**1. 启动 FastAPI 后端**

```bash
cd backend
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
# 编辑 backend/.env，填入 OPENAI_API_KEY（以及可选的 OPENAI_BASE_URL / DEFAULT_MODEL）
uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```

**2. 启动 Next.js 前端（新开终端）**

```bash
cd frontend
npm install
cp .env.example .env.local
npm run dev
```

**3. 发起首个多智能体任务**

访问 http://localhost:3000/start，选择「深度研究」或「编程任务」，即可在工作台实时观看多智能体协作与评审全过程。

> **提示**：完成 `backend/venv` 和 `frontend/node_modules` 安装后，也可直接在项目根目录执行 `bash start.sh`（调用 `dev_manager.py` 同时托管前后端进程）。

## 环境变量说明

| 配置文件 | 变量名 | 必填 | 默认值 | 说明 |
| :--- | :--- | :---: | :--- | :--- |
| `backend/.env` | `OPENAI_API_KEY` | 是 | — | OpenAI 或兼容协议的 API Key |
| `backend/.env` | `OPENAI_BASE_URL` | 否 | OpenAI 官方地址 | 自定义兼容接口地址（如 DeepSeek / OpenRouter / 本地代理） |
| `backend/.env` | `DEFAULT_MODEL` | 否 | `gpt-4o-mini` | 监督与执行智能体默认使用的模型名称 |
| `backend/.env` | `SECRET_KEY` | 生产必填 | 开发默认值 | JWT 签名密钥，线上部署请务必替换 |
| `backend/.env` | `CORS_ORIGINS` | 否 | localhost:3000/8000 | 逗号分隔的额外允许跨域来源 |
| `frontend/.env.local` | `NEXT_PUBLIC_API_URL` | 是 | `http://localhost:8000` | 浏览器访问的后端 API 地址 |

## 项目结构

```text
AutomatedAILabor/
├── backend/                   # FastAPI + LangGraph 编排后端
│   ├── agent/
│   │   ├── nodes/             # supervisor、research、generate、code、local_execution
│   │   ├── state.py           # 共享 AgentState 状态定义
│   │   └── workflow.py        # LangGraph 状态机与断点配置
│   ├── main.py                # REST 与 SSE 流式接口入口
│   ├── auth.py                # JWT 与 bcrypt 认证模块
│   ├── database.py            # SQLite / SQLAlchemy 连接配置
│   ├── models.py              # User 与 Job 数据模型
│   ├── Dockerfile
│   ├── .env.example
│   └── requirements.txt
├── frontend/                  # Next.js 16 (App Router) + React 19 + TailwindCSS v4
│   ├── app/                   # 首页、任务发起页、SSE 实时工作台、统计分析页
│   ├── components/            # AgentTopologyMap、AppShell、Hero、Pricing 等组件
│   ├── lib/                   # API 请求封装与 useAgentStream SSE Hook
│   ├── Dockerfile
│   └── .env.example
├── tests/                     # 沙箱验证脚本与手动连通性测试脚本
├── docs/                      # 架构文档、需求文档、视觉资源、版本说明与发布包
├── docker-compose.yml         # 全栈容器编排配置
├── dev_manager.py             # 本地前后端双进程守护脚本
├── start.sh                   # 本地一键启动脚本
└── CONTRIBUTING.md
```

## 路线图

- [x] Supervisor → 人工确认断点 → Executor → 沙箱执行 → 质量评审 LangGraph 闭环
- [x] 基于 SSE 的实时流式工作台、阶段高亮与产物版本切换
- [x] 多文件 Python 本地沙箱运行与报错自动回传修复
- [x] Token 用量与成本统计分析看板
- [ ] 可插拔真实联网搜索源（在 `research_node` 支持 Tavily / Brave / DuckDuckGo 切换）
- [ ] 容器级代码执行沙箱（隔离不可信代码执行）
- [ ] Automated Coder：输入 GitHub Issue 自动产出 Pull Request
- [ ] PostgreSQL + LangGraph 持久化 Checkpointer 支持多实例部署

## 参与贡献

欢迎提交 Issue、功能建议和 Pull Request！贡献代码前请先阅读 [CONTRIBUTING.md](CONTRIBUTING.md)，提交反馈时可使用 [Bug 反馈模板](.github/ISSUE_TEMPLATE/bug_report.md) 或 [功能建议模板](.github/ISSUE_TEMPLATE/feature_request.md)。

## 开源协议

本项目基于 [MIT License](LICENSE) 开源。
