---
date: 2026-02-13T00:00:00Z
git_commit: 0754709
branch: main
repository: yokeflow2
topic: "YokeFlow 2 Architecture and Key Features Overview"
tags: [research, codebase, architecture, overview]
status: complete
last_updated: 2026-02-13
last_updated_note: "Added follow-up: End-to-end user journey for building a project"
---

# Research: YokeFlow 2 Architecture and Key Features Overview

**Date**: 2026-02-13
**Git Commit**: 0754709
**Branch**: main
**Repository**: yokeflow2

## Research Question

Provide a high-level understanding of the architecture and key features of this application. How does it work and what does it do?

## Summary

YokeFlow 2 is an **autonomous AI development platform** that uses Claude to build complete applications over multiple sessions with zero human coding. It supports both **greenfield** (build from scratch) and **brownfield** (modify existing codebases) workflows. The platform orchestrates Claude across a planning phase (Session 0, using Opus) and iterative coding phases (Sessions 1+, using Sonnet), with each session picking up tasks, implementing them inside a Docker sandbox, verifying results via browser automation, and committing code automatically.

The architecture is **API-first**: a FastAPI backend (60+ endpoints) manages projects, sessions, and tasks; a Next.js Web UI provides a dashboard; PostgreSQL stores all state; and an MCP (Model Context Protocol) server gives Claude structured tools for task management. Supporting systems include an 8-phase quality system, command-level security validation, structured logging, session checkpointing for crash recovery, and an intervention system for human-in-the-loop when the agent gets stuck.

---

## Detailed Findings

### 1. What YokeFlow 2 Does

YokeFlow 2 automates the entire software development lifecycle:

1. **User provides a spec** — either `app_spec.txt` (greenfield) or `change_spec.md` (brownfield)
2. **Session 0 (Planning)** — Claude Opus reads the spec, creates a roadmap of epics, tasks, and test requirements in PostgreSQL
3. **Sessions 1+ (Coding)** — Claude Sonnet picks up the next task, implements it in a Docker sandbox, runs tests, verifies in a browser via Playwright, updates the database, and git commits
4. **Auto-continue** — Sessions loop automatically with a configurable delay until all tasks are complete or intervention is needed
5. **Quality gates** — After each session, metrics are evaluated and deep reviews triggered if quality is low
6. **Completion review** — When all epics are done, the project is reviewed against the original spec

### 2. High-Level Architecture

```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│   Next.js Web   │────▶│   FastAPI REST    │────▶│   PostgreSQL    │
│   UI (port 3000)│     │   API (port 8000) │     │   (port 5432)   │
└─────────────────┘     └────────┬─────────┘     └────────┬────────┘
                                 │                         │
                        ┌────────▼─────────┐      ┌───────▼────────┐
                        │   Orchestrator    │      │  MCP Task Mgr  │
                        │ (session lifecycle│      │  (TypeScript)  │
                        │  greenfield +     │      │  15+ tools     │
                        │  brownfield)      │      └───────┬────────┘
                        └────────┬─────────┘              │
                                 │                         │
                        ┌────────▼─────────┐      ┌───────▼────────┐
                        │   Agent Loop     │──────│  Claude SDK    │
                        │ (picks tasks,    │      │  (Opus/Sonnet) │
                        │  implements,     │      └────────────────┘
                        │  verifies)       │
                        └────────┬─────────┘
                                 │
                        ┌────────▼─────────┐
                        │  Docker Sandbox  │
                        │  (code execution │
                        │   + Playwright)  │
                        └──────────────────┘
```

**Key entry points:**
- `server/api/start.py` — Starts the FastAPI server on port 8000
- `server/agent/orchestrator.py` — Session lifecycle management
- `server/agent/agent.py:100` — `run_agent_session()` core agent loop
- `mcp-task-manager/src/index.ts` — MCP server for task management tools

### 3. Core Workflow: Session Lifecycle

#### Session 0 — Initialization (`server/agent/orchestrator.py:534`)

**Greenfield** (`create_project()`, line 103):
1. Creates project directory in `generations/`
2. Copies `app_spec.txt` into the project
3. Stores project in PostgreSQL
4. Claude Opus reads the spec and creates epics → tasks → tests via MCP tools
5. Runs `init.sh` to scaffold the project

**Brownfield** (`create_brownfield_project()`, line 201):
1. Imports codebase via `CodebaseImporter` (local path or GitHub URL)
2. Analyzes codebase: detects 20+ languages, 15+ frameworks, test systems, CI (`server/agent/codebase_import.py:358-562`)
3. Writes `change_spec.md` and creates a feature branch
4. Claude Opus creates scoped epics/tasks for the modifications (not a full rewrite)
5. Brownfield-specific prompts enforce regression safety

#### Sessions 1+ — Coding (`server/agent/orchestrator.py:587`)

Auto-continue loop:
1. Check project completion, max iterations, stop flags (lines 647-694)
2. Call `start_session()` which runs `run_agent_session()` (line 712)
3. Agent loop processes Claude SDK messages (line 168-498 in `agent.py`):
   - Gets next task via `mcp__task-manager__get_next_task`
   - Implements the task in Docker sandbox
   - Runs tests and browser verification via Playwright
   - Updates task status via `mcp__task-manager__update_task_status`
   - Quality gate checks on task completion
4. Check if all tasks done → mark project complete (lines 729-800)
5. If session errored/blocked → break loop; otherwise continue

### 4. Data Model — 3-Tier Hierarchy

PostgreSQL schema (`schema/postgresql/schema.sql`, 2,500 lines):

```
projects (UUID PK)
  ├── epics (SERIAL PK, FK → projects)
  │     ├── tasks (SERIAL PK, FK → epics + projects)
  │     │     └── task_tests (SERIAL PK, FK → tasks + projects)
  │     └── epic_tests (integration tests)
  ├── sessions (UUID PK, FK → projects)
  │     ├── session_checkpoints (UUID PK, FK → sessions)
  │     └── paused_sessions (UUID PK, FK → sessions)
  └── session_deep_reviews (quality reviews)
```

**19 tables** total, **17 views** (progress tracking, intervention monitoring, checkpoint recovery), **18 functions** (atomic operations like `pause_session()`, `resume_session()`).

**Key views:**
- `v_next_task` — Finds the next incomplete task by epic/task priority (`schema.sql:479-495`)
- `v_progress` — Aggregates completion percentages across all tiers (`schema.sql:446-474`)
- `v_active_interventions` — Shows unresolved session blockers (`schema.sql:749-774`)
- `v_resumable_checkpoints` — Valid resume points for crashed sessions

### 5. API Layer — 60+ Endpoints

FastAPI application (`server/api/app.py`) with Pydantic validation (`server/api/validation.py`, 20+ models):

| Endpoint Group | Examples | Purpose |
|---------------|----------|---------|
| Health | `/health`, `/health/detailed` | System monitoring |
| Projects | `GET/POST /api/projects`, `POST /api/projects/import` | Project CRUD + brownfield import |
| Sessions | `POST /api/sessions/{id}/pause`, `POST /api/sessions/{id}/resume` | Session lifecycle control |
| Tasks | `GET /api/tasks/{id}`, `PUT /api/tasks/{id}/status` | Task management |
| Epics | `GET /api/epics/{id}/progress` | Epic tracking |
| Quality | `GET /api/sessions/{id}/quality-review` | Quality metrics |
| Brownfield | `POST /api/projects/{id}/rollback` | Rollback brownfield changes |
| WebSocket | `WS /ws/sessions/{id}` | Real-time session updates |

### 6. MCP Task Manager — 15+ Tools

TypeScript MCP server (`mcp-task-manager/src/index.ts`) communicates with Claude via the Model Context Protocol:

| Tool | Purpose |
|------|---------|
| `get_next_task` | Get next pending task for a project |
| `start_task` | Mark task as in-progress |
| `update_task_status` | Mark task complete/blocked/failed |
| `create_epic` / `create_task` / `create_test` | Session 0 roadmap creation |
| `expand_epic` | Batch-create tasks for an epic |
| `update_test_result` | Record test pass/fail |
| `task_status` / `list_epics` / `list_tasks` / `list_tests` | Query tools |
| `log_session` | Session event logging |

### 7. Web UI — Next.js Dashboard

Next.js app (`web-ui/`) with:
- **Dashboard** — Project listing with status badges (`web-ui/src/app/page.tsx`)
- **Project detail** — Epic/task hierarchy with progress bars (`web-ui/src/app/projects/[id]/page.tsx`)
- **Create page** — Greenfield spec input + brownfield import mode
- **Quality dashboard** — Session reviews and metrics
- **Intervention dashboard** — Paused session management
- **API client** — Type-safe `ApiClient` class (`web-ui/src/lib/api.ts`)
- **WebSocket client** — Real-time session updates (`web-ui/src/lib/websocket.ts`)

### 8. Docker Sandbox

`server/sandbox/manager.py` manages isolated execution environments:

- **Container reuse** — Containers kept alive across coding sessions; only recreated on greenfield init (lines 236-281)
- **Volume mounting** — Project directory mounted at `/workspace` with read-write access (line 347-352)
- **Cleanup** — Kills stray processes (node, npm, python) between sessions (lines 397-435)
- **Command execution** — Agent uses `bash_docker` MCP tool (NOT `execute_command`) for all commands
- **Playwright** — Headless Chromium runs inside the container for browser verification

### 9. Quality System — 8 Phases

| Phase | Component | Location |
|-------|-----------|----------|
| 1 | Quick metrics (zero-cost) | `server/quality/metrics.py` |
| 2 | Deep reviews (Claude-powered) | `server/quality/reviews.py` |
| 3 | Quality gates (task/epic) | `server/quality/gates.py` |
| 4 | Prompt improvement analysis | `server/quality/prompt_analyzer.py` |
| 5 | Epic re-testing | Database functions + MCP tools |
| 6 | Enhanced review triggers | 7 quality-based conditions in `server/utils/observability.py:506-572` |
| 7 | Project completion review | `server/quality/completion_analyzer.py` |
| 8 | Prompt improvement aggregation | Proposal generation from review data |

**Quality score** calculated after each session (0-10 scale, `observability.py:460-504`):
- Starts at 10, penalized for errors (absolute count + rate), long-running tools
- Bonus for browser verifications
- Deep review triggered if score < 7, error count >= 30, or other conditions

### 10. Production Hardening

**Database retry logic** (`server/database/retry.py`):
- `@with_retry()` decorator with exponential backoff + jitter
- 20+ PostgreSQL transient error codes recognized
- Applied to all database operations

**Intervention system** (`server/agent/session_manager.py`):
- Detects when agent is stuck (retry loops, critical errors)
- Pauses session and saves state to `paused_sessions` table
- Human resolves via API → resume with context-aware prompt

**Session checkpointing** (`server/agent/checkpoint.py`):
- Saves full conversation history, task state, and metrics at key points
- Enables crash recovery: restore from checkpoint and continue
- Validation before resume to detect state drift

### 11. Security

Blocklist approach (`server/utils/security.py`):
- **Blocked commands**: sudo, apt, rm (without validation), dd, reboot, etc.
- **Extra validation**: `rm` (blocks system paths, protects critical files), `chmod` (only allows +x), `pkill` (only dev processes)
- **Fail-safe**: Unparseable commands blocked by default
- Designed for Docker isolation — agent has autonomy within containers

### 12. Error Handling

Structured error hierarchy (`server/utils/errors.py`):
- Base `YokeFlowError` with category, error_code, recoverable flag, context dict
- 10 error categories, 30+ specific error types
- `to_dict()` method for API response serialization
- Recoverable flag drives retry logic in database and sandbox layers

### 13. Logging & Observability

**Structured logging** (`server/utils/logging.py`):
- JSON format for production (ELK/Datadog ready)
- Colored dev format for terminal
- Context variables auto-inject session_id, project_id, correlation_id

**Session logging** (`server/utils/observability.py`):
- Dual output: JSONL (machine) + TXT (human) per session
- Tracks every tool call, assistant message, error
- MetricsCollector for comprehensive session analytics

### 14. Configuration

Priority: Web UI settings > `.yokeflow.yaml` config file > Environment variables > Defaults

Key config classes (`server/utils/config.py`):

| Config Class | Key Settings |
|-------------|-------------|
| `ModelConfig` | Opus for planning, Sonnet for coding |
| `TimingConfig` | 3s auto-continue delay, 120s sandbox timeout |
| `SandboxConfig` | Docker image, memory (2g), CPU (2.0) |
| `DatabaseConfig` | PostgreSQL connection URL |
| `InterventionConfig` | Enabled flag, max retries (3) |
| `VerificationConfig` | Test timeout (30s), coverage threshold (80%) |
| `BrownfieldConfig` | Feature branch prefix, regression test settings |

---

## Code References

| File | Lines | Description |
|------|-------|-------------|
| `server/api/start.py` | 1-49 | API server startup with uvicorn |
| `server/api/app.py` | 1-850+ | FastAPI application, 60+ endpoints |
| `server/api/validation.py` | 1-280 | 20+ Pydantic validation models |
| `server/agent/orchestrator.py` | 69-98 | AgentOrchestrator class definition |
| `server/agent/orchestrator.py` | 103-199 | Greenfield project creation |
| `server/agent/orchestrator.py` | 201-334 | Brownfield project creation |
| `server/agent/orchestrator.py` | 534 | Session 0 initialization entry point |
| `server/agent/orchestrator.py` | 587 | Coding sessions auto-continue loop |
| `server/agent/orchestrator.py` | 804 | Core session executor |
| `server/agent/orchestrator.py` | 1052-1086 | Prompt selection (greenfield vs brownfield) |
| `server/agent/agent.py` | 100 | `run_agent_session()` entry point |
| `server/agent/agent.py` | 168-498 | Message processing loop |
| `server/agent/agent.py` | 229-390 | Tool execution flow with quality checks |
| `server/agent/codebase_import.py` | 161-247 | Local codebase import |
| `server/agent/codebase_import.py` | 249-356 | GitHub codebase import |
| `server/agent/codebase_import.py` | 358-562 | Codebase analysis (languages, frameworks, tests) |
| `server/agent/codebase_import.py` | 564-615 | Git branch setup for brownfield |
| `server/agent/session_manager.py` | 26-90 | Pause session with intervention tracking |
| `server/agent/session_manager.py` | 92-162 | Resume session with context prompt |
| `server/agent/checkpoint.py` | 50-117 | Checkpoint creation |
| `server/agent/checkpoint.py` | 242-318 | Checkpoint recovery |
| `server/agent/models.py` | 1-62 | Session status/type enums and dataclass |
| `server/database/operations.py` | 34-97 | TaskDatabase class with connection pooling |
| `server/database/operations.py` | 121-163 | `create_project()` with brownfield support |
| `server/database/operations.py` | 967-1015 | `get_next_task()` with test requirements |
| `server/database/connection.py` | 99-131 | `get_db()` singleton pattern |
| `server/database/retry.py` | 42-94 | RetryConfig + transient error codes |
| `server/database/retry.py` | 176-270 | `@with_retry()` decorator |
| `server/utils/config.py` | 1-150 | Configuration dataclasses |
| `server/utils/errors.py` | 1-409 | Error hierarchy (30+ types) |
| `server/utils/logging.py` | 33-134 | StructuredLogFormatter (JSON) |
| `server/utils/logging.py` | 208-251 | PerformanceLogger context manager |
| `server/utils/observability.py` | 51-110 | SessionLogger initialization |
| `server/utils/observability.py` | 380-458 | Session finalization with metrics |
| `server/utils/observability.py` | 460-504 | Quality score v2 calculation |
| `server/utils/observability.py` | 506-572 | Deep review trigger conditions |
| `server/utils/security.py` | 16-59 | Blocked commands list |
| `server/utils/security.py` | 216-512 | Extra validation (pkill, chmod, rm) |
| `server/utils/security.py` | 533-596 | `bash_security_hook()` entry point |
| `server/quality/reviews.py` | 100-329 | Deep session review flow |
| `server/quality/gates.py` | 144-240 | Task quality gate |
| `server/quality/integration.py` | 28-85 | Quality system orchestrator integration |
| `server/quality/prompt_analyzer.py` | 43-729 | Prompt improvement analysis |
| `server/sandbox/manager.py` | 166-518 | DockerSandbox implementation |
| `server/sandbox/manager.py` | 542-797 | SandboxManager factory |
| `schema/postgresql/schema.sql` | 83-143 | Projects table |
| `schema/postgresql/schema.sql` | 202-252 | Epics + tasks tables |
| `schema/postgresql/schema.sql` | 255-299 | Task tests table |
| `schema/postgresql/schema.sql` | 446-517 | Core views (v_progress, v_next_task, v_epic_progress) |
| `schema/postgresql/schema.sql` | 646-894 | Production hardening tables + functions |
| `mcp-task-manager/src/index.ts` | 1-580 | MCP server with 15+ tools |
| `web-ui/src/lib/api.ts` | 1-100 | Frontend API client |
| `web-ui/src/app/page.tsx` | 1-80 | Dashboard page |
| `docker-compose.yml` | 1-57 | PostgreSQL + pgAdmin services |

## Architecture Documentation

### Module Structure

```
server/
├── agent/       (9 files)  Session orchestration, agent loop, checkpoints, interventions
├── api/         (7 files)  REST API, authentication, validation, route modules
├── database/    (3 files)  PostgreSQL operations, connection pooling, retry logic
├── client/      (3 files)  Claude SDK client, Playwright client, prompt loading
├── quality/     (9 files)  Reviews, metrics, gates, prompt analysis, completion review
├── verification/(4 files)  Task verification, epic validation, test generation
├── sandbox/     (3 files)  Docker/local/E2B sandbox management
├── utils/       (13 files) Config, logging, errors, security, observability
├── coverage/    (2 files)  Test coverage analysis
├── generation/  (5 files)  Spec generation and context management
└── tools/       (2 files)  Custom MCP tools
```

### Key Design Decisions

| Decision | Rationale |
|----------|-----------|
| **PostgreSQL over SQLite** | Production-ready, async operations, JSONB flexibility, UUID-based IDs |
| **MCP over shell scripts** | Protocol-based, structured I/O, no injection risks, language-agnostic |
| **Tasks created upfront** | Full visibility from day 1, accurate progress tracking, user can review roadmap |
| **Dual models (Opus + Sonnet)** | Opus for comprehensive planning, Sonnet for fast/cheap coding |
| **Blocklist security** | Agent autonomy with safety, designed for containers |
| **Brownfield as copy** | Originals safe in place, feature branches isolate changes |
| **Container reuse** | Avoids setup cost per session, state persists for dev servers |
| **JSONB metadata** | Flexible schema evolution without migrations |

### Technology Stack

| Layer | Technology |
|-------|-----------|
| Backend API | Python 3, FastAPI, uvicorn, asyncpg |
| Database | PostgreSQL 16, UUID PKs, JSONB, custom types/views/functions |
| Frontend | Next.js (React), TypeScript, Tailwind CSS |
| AI | Claude SDK (Opus for planning, Sonnet for coding) |
| Task Management | MCP (Model Context Protocol), TypeScript server |
| Sandbox | Docker containers with volume mounts |
| Browser Testing | Playwright (headless Chromium inside Docker) |
| Validation | Pydantic v2 (20+ models) |
| Logging | Structured JSON + colored dev output |

## Open Questions

- E2B sandbox integration is defined but not yet implemented (`server/sandbox/manager.py:520-540`)
- GitHub push/PR automation is planned but not yet built (mentioned in `YOKEFLOW_FUTURE_PLAN.md`)
- Non-UI project support (CLI-only workflow) is on the roadmap

---

## Follow-up Research: End-to-End User Journey

**Question**: How would I use this project? If I had a software project, what would I have to do, end to end, to get that built using this solution?

### End-to-End Summary

Building an application with YokeFlow 2 follows a 6-step journey: **Setup** (one-time) → **Write Spec** → **Create Project** → **Initialize** (Session 0) → **Coding Sessions** (auto-continue) → **Monitor & Complete**. The entire coding phase is autonomous — the user's main job is writing a good spec and watching progress.

---

### Step 1: One-Time Platform Setup

**Prerequisites** (`README.md:61-66`): Node.js 20+, Python 3.9+, Docker

**Setup Commands** (from `QUICKSTART.md:36-61`):

```bash
# 1. Clone repo and install Claude Code CLI
npm install -g @anthropic-ai/claude-code
claude setup-token

# 2. Configure environment
cp .env.example .env
# Edit .env → set CLAUDE_CODE_OAUTH_TOKEN

# 3. Start PostgreSQL
docker-compose up -d

# 4. Initialize database schema
python scripts/init_database.py --docker

# 5. Install Python dependencies
pip install -r requirements.txt

# 6. Build MCP task manager
cd mcp-task-manager && npm install && npm run build && cd ..

# 7. Set up Web UI
cd web-ui && cp .env.local.example .env.local && npm install && cd ..

# 8. (Optional) Build Docker sandbox image for isolated execution
./scripts/build-docker-image.sh
```

**Start the platform** (3 terminals, from `QUICKSTART.md:78-94`):

```bash
# Terminal 1: API Server
python server/api/start.py          # → http://localhost:8000

# Terminal 2: Web UI
cd web-ui && npm run dev             # → http://localhost:3000

# Terminal 3: (Optional) Docker watchdog
./scripts/docker-watchdog.sh &       # Auto-restarts Docker if it crashes
```

**Verify** (`QUICKSTART.md:180-214`):
- `curl http://localhost:8000/health` → healthy status
- `http://localhost:3000` → YokeFlow dashboard
- `http://localhost:8000/docs` → Swagger API docs

**Key configuration file** (`.yokeflow.yaml:1-25`):

```yaml
models:
  initializer: claude-opus-4-5-20251101    # Planning model (Session 0)
  coding: claude-sonnet-4-5-20250929       # Implementation model (Sessions 1+)
sandbox:
  type: docker                              # "docker" (isolated) or "local" (direct)
  docker_image: yokeflow-playwright:latest
  docker_memory_limit: 3g
timing:
  auto_continue_delay: 3                    # Seconds between sessions
project:
  max_iterations: null                      # null = unlimited sessions
```

---

### Step 2: Write Your Specification

This is the user's primary creative input. YokeFlow supports three spec formats:

#### Option A: Single-File Spec (`app_spec.txt`)

Write a markdown file describing your application. Example from `example-specs/app_spec.txt:1-80`:

```markdown
# My Application

## Project Overview
Build a [description of what you want].

Tech Stack:
- [framework/language choices]
- [database choices]
- [port number]

## Core Features

### 1. [Feature Area]
- [Requirement 1]
- [Requirement 2]

### 2. API Endpoints
GET /endpoint - Description
POST /endpoint - Description

## Success Criteria
- [What "done" looks like]
```

The initializer prompt (`prompts/initializer_prompt.md:38-45`) reads this file and creates the full roadmap from it.

#### Option B: Multi-File Spec (`spec/` directory)

For complex projects, provide multiple files (`docs/example-specs.md:110-127`):

```
spec/
├── main.md           # Primary file (auto-detected)
├── api-design.md     # API endpoint definitions
├── database-schema.md # Database schemas
├── ui-design.md      # UI specifications
└── example-auth.py   # Reference code
```

The initializer reads `main.md` first, then lazy-loads other files as needed (`prompts/initializer_prompt.md:47-59`).

#### Option C: AI-Generated Spec

The Web UI offers an "Generate with AI" mode (`docs/ai-spec-generation.md:70-105`):
1. Select "Generate with AI" on the create page
2. Describe your application in natural language
3. Optionally upload context files (mockups, requirements)
4. AI generates a structured specification
5. Review, edit, and validate before proceeding

**API**: `POST /api/generate-spec` with Server-Sent Events for streaming progress.

#### Brownfield: Change Spec (`change_spec.md`)

For modifying existing codebases, write what you want to change (`prompts/initializer_prompt_brownfield.md:80-88`):

```markdown
## Changes Requested

1. Add pagination to the user list API
   - Offset/limit parameters
   - Backward compatible response format

2. Fix login session expiry bug
   - Sessions currently expire after 5 minutes
   - Should be 24 hours

3. Add dark mode toggle to settings page
```

The brownfield initializer creates scoped epics (5-15) focused only on the requested changes, not the entire app (`prompts/initializer_prompt_brownfield.md:103-119`).

---

### Step 3: Create the Project

#### Via Web UI (`web-ui/src/app/create/page.tsx:17-420`)

Navigate to `http://localhost:3000/create`. The page offers three modes:

**Upload Mode** (greenfield):
1. Enter project name (lowercase, hyphens/underscores allowed — validated with `/^[a-z0-9_-]+$/` at line 435)
2. Drag-and-drop spec file(s) (supports `.txt, .md, .py, .ts, .js, .json, .yaml, .sql, .sh, .css, .html` at line 504)
3. Select sandbox type: Docker (recommended) or Local (line 881-898)
4. Optionally pick models (Advanced Options, lines 901-954)
5. Click "Create Project"

**Import Mode** (brownfield, lines 784-877):
1. Enter project name
2. Choose source: GitHub URL or local path
3. Enter source URL/path and branch
4. Write change specification in textarea
5. Click "Import & Create"

**Generate Mode** (AI-assisted):
1. Describe your app in natural language
2. AI generates a structured spec
3. Review and edit
4. Create project from generated spec

#### Via API

**Greenfield** (`server/api/app.py:921-995`):
```bash
curl -X POST http://localhost:8000/api/projects \
  -F "name=my-todo-app" \
  -F "spec_files=@app_spec.txt" \
  -F "sandbox_type=docker"
```

**Brownfield** (`server/api/app.py:997-1063`):
```bash
curl -X POST http://localhost:8000/api/projects/import \
  -F "name=my-existing-app" \
  -F "source_url=https://github.com/user/repo" \
  -F "branch=main" \
  -F "change_spec_content=Add pagination to user list API"
```

**What happens behind the scenes** (`server/agent/orchestrator.py:103-199`):

1. Creates `generations/<project_name>/` directory
2. Copies spec files into the project directory
3. For brownfield: clones/copies codebase, runs analysis (20+ languages, 15+ frameworks detected at `codebase_import.py:358-562`), creates feature branch (`yokeflow/modifications`)
4. Creates database record in PostgreSQL
5. Returns project ID

---

### Step 4: Initialize (Session 0)

#### Trigger

**Web UI**: Click "Initialize Project" on the project detail page
**API** (`server/api/app.py:2077-2161`):
```bash
curl -X POST http://localhost:8000/api/projects/{project_id}/initialize
```

This runs asynchronously (returns immediately with `status: "pending"`, line 2138-2150).

#### What Session 0 Does

The orchestrator calls `start_initialization()` (`orchestrator.py:534-585`) which launches a Claude Opus session.

**Greenfield** (from `prompts/initializer_prompt.md:61-303`):
1. Reads `app_spec.txt` (or `spec/` directory)
2. Creates 15-25 epics representing major features via `mcp__task-manager__create_epic`
3. Expands each epic with 8-15 detailed tasks via `mcp__task-manager__expand_epic` (100-400 tasks total)
4. Creates 1-3 test requirements per task + 1-2 integration tests per epic via `mcp__task-manager__create_test` (250-800 tests total)
5. Scaffolds project structure (directories, config files)
6. Initializes git repository

**Brownfield** (from `prompts/initializer_prompt_brownfield.md:40-189`):
1. Explores existing codebase structure
2. Reviews pre-computed codebase analysis (languages, frameworks, test systems)
3. Reads `change_spec.md`
4. Creates 5-15 scoped epics for requested changes only
5. Creates tasks that reference specific existing files to modify
6. Includes regression test requirements

**Duration**: Typically 3-10 minutes depending on project complexity.

---

### Step 5: Autonomous Coding Sessions (Sessions 1+)

#### Trigger

**Web UI**: Click "Start Coding Sessions" on the project detail page
**API** (`server/api/app.py:2253-2333`):
```bash
curl -X POST http://localhost:8000/api/projects/{project_id}/coding/start \
  -H "Content-Type: application/json" \
  -d '{"max_iterations": 0}'   # 0 = unlimited
```

#### What Happens

The orchestrator starts an auto-continue loop (`orchestrator.py:647-802`):

```
REPEAT until all tasks done:
  1. Check stop conditions (max_iterations, stop flag, project complete)
  2. Wait auto_continue_delay seconds (default: 3)
  3. Start a coding session with Claude Sonnet
  4. Agent loop (agent.py:168-498):
     a. Get next task → mcp__task-manager__get_next_task
     b. Start task → mcp__task-manager__start_task
     c. Implement the task in Docker sandbox
     d. Get test requirements → mcp__task-manager__get_task_tests
     e. Verify each requirement (browser, curl, build)
     f. Record test results → mcp__task-manager__update_task_test_result
     g. Mark task done → mcp__task-manager__update_task_status(done=true)
     h. Git commit changes
     i. Get next task... (continues within same session)
  5. On session end:
     - Quality score calculated (observability.py:460-504)
     - Deep review triggered if score < 7 (observability.py:506-572)
     - Check if all tasks complete → mark project done
  6. If error/blocked → intervention system pauses session
  7. Otherwise → auto-continue to next session
```

**Brownfield coding rules** (`prompts/coding_preamble_brownfield.md:5-20`): Preserve existing conventions, minimize blast radius, run existing tests before/after changes, work on feature branch only.

---

### Step 6: Monitor, Intervene, and Complete

#### Monitoring Progress

**Web UI Project Page** (`web-ui/src/app/projects/[id]/page.tsx:57-207`):
- **Overview tab**: Project metadata and status
- **Progress tab**: Epic/task completion bars with percentages (polls every 5 seconds at line 169)
- **Sessions tab**: Session history with log viewing
- **Quality tab**: Quality metrics and reviews

**API Endpoints**:
- `GET /api/projects/{id}` — Project details (`app.py:330-359`)
- `GET /api/projects/{id}/progress` — Completion stats from `v_progress` and `v_epic_progress` views (`app.py:361-407`)
- `GET /api/sessions/{id}/logs?format=txt` — Session logs (`app.py:572-625`)
- `WS /ws/sessions/{id}/logs` — Real-time log streaming via WebSocket (`app.py:844-903`)

#### Handling Interventions

When the agent gets stuck (retry limit exceeded, critical error, timeout), the intervention system activates:

1. **Auto-detection** (`server/agent/intervention.py:97-146`): Monitors retry counts per task. After `MAX_RETRIES_BEFORE_INTERVENTION` (default 3) failures, classifies the blocker type (authentication, permission, network, configuration, timeout).

2. **Session pauses** (`server/agent/session_manager.py:126-198`): Creates a `paused_sessions` record with reason, blocker info, and current task context.

3. **User notification** (`web-ui/src/components/InterventionDashboard.tsx:45-88`): The intervention dashboard polls every 10 seconds and shows yellow-bordered cards for each blocked session.

4. **User resolves** (lines 177-245): Click "Resolve & Resume", enter resolution notes, and the session continues with a context-aware resume prompt.

**API**:
```bash
# View active interventions
curl http://localhost:8000/api/interventions/active

# Resume a paused session
curl -X POST http://localhost:8000/api/sessions/{id}/resume \
  -H "Content-Type: application/json" \
  -d '{"paused_session_id": "uuid", "resolution_notes": "Fixed the API key in .env"}'
```

#### Stopping Sessions

**Web UI**: Click "Stop After Current Session" — sets a flag (`orchestrator.py:659`) that breaks the loop after the current session finishes gracefully.

**API**:
```bash
curl -X POST http://localhost:8000/api/projects/{project_id}/coding/stop
```

#### Project Completion

When all tasks are done (`orchestrator.py:729-800`):
1. Orchestrator detects `completed_tasks == total_tasks`
2. Calls `db.mark_project_complete()` (`operations.py:502-524`)
3. Triggers completion review — Claude Opus compares the original spec against the implementation (`quality/reviews.py:337-468`)
4. Docker sandbox stopped
5. Web UI shows completion dashboard (`CompletionDashboard.tsx:52-245`) with:
   - Celebration header with stats (requirements met, tasks completed, tests passed)
   - Requirements breakdown (fully met / partially met / missing)
   - Overall AI assessment
   - Download project button (creates ZIP via `GET /api/projects/{id}/download`)

---

### Where the Built Application Lives

The generated application is in `generations/<project_name>/`:

```
generations/my-todo-app/
├── app_spec.txt              # Your original specification
├── init.sh                   # Initialization script (ran in Session 0)
├── package.json              # Dependencies (varies by tech stack)
├── src/                      # Application source code
│   ├── app/                  # (generated by agent)
│   └── ...
├── tests/                    # Test files
├── README.md                 # Generated documentation
├── logs/                     # Session logs
│   ├── session_001_*.jsonl   # Machine-readable
│   └── session_001_*.txt     # Human-readable
└── [framework-specific files]
```

The Docker sandbox mounts this directory at `/workspace` with read-write access (`sandbox/manager.py:347-352`), so all code changes by the agent appear immediately on the host filesystem.

---

### Quick Reference: The Complete Journey

| Step | Action | Where | Time |
|------|--------|-------|------|
| **1. Setup** | Install dependencies, start PostgreSQL, build MCP | Terminal | ~10 min (one-time) |
| **2. Write Spec** | Create `app_spec.txt` or `change_spec.md` | Text editor | User-dependent |
| **3. Create Project** | Upload spec via Web UI or API | `http://localhost:3000/create` | ~5 seconds |
| **4. Initialize** | Click "Initialize" → Claude Opus creates roadmap | Web UI project page | 3-10 minutes |
| **5. Code** | Click "Start Coding" → Sonnet implements autonomously | Web UI project page | Minutes to hours |
| **6. Monitor** | Watch progress bars, view logs, handle interventions | Web UI project page | Passive |
| **7. Complete** | Review completion report, download project | Web UI completion dashboard | ~2 minutes |

### Code References (Follow-up)

| File | Lines | Description |
|------|-------|-------------|
| `QUICKSTART.md` | 36-94 | Setup commands and startup instructions |
| `.env.example` | 1-118 | Environment variable template |
| `.yokeflow.yaml` | 1-25 | Platform configuration |
| `docker-compose.yml` | 2-28 | PostgreSQL service definition |
| `scripts/init_database.py` | 77-302 | Database initialization script |
| `scripts/build-docker-image.sh` | 1-62 | Docker sandbox image build |
| `docker/Dockerfile.agent-sandbox-playwright` | 1-46 | Sandbox Dockerfile |
| `example-specs/app_spec.txt` | 1-232 | Simple Todo API spec example |
| `example-specs/app_spec_claude_ai.txt` | 1-678 | Complex Claude.ai clone spec example |
| `example-specs/multi-file-spec/` | — | Multi-file specification example |
| `prompts/initializer_prompt.md` | 38-303 | What the initializer does with your spec |
| `prompts/initializer_prompt_brownfield.md` | 40-189 | Brownfield initializer workflow |
| `prompts/coding_prompt_docker.md` | 149-685 | Coding agent task loop and verification |
| `prompts/coding_preamble_brownfield.md` | 5-20 | Brownfield coding rules |
| `web-ui/src/app/create/page.tsx` | 17-1034 | Project creation page (3 modes) |
| `web-ui/src/lib/api.ts` | 120-176 | Frontend API client methods |
| `server/api/app.py` | 921-995 | POST /api/projects endpoint |
| `server/api/app.py` | 997-1063 | POST /api/projects/import endpoint |
| `server/api/app.py` | 2077-2161 | POST /api/projects/{id}/initialize |
| `server/api/app.py` | 2253-2333 | POST /api/projects/{id}/coding/start |
| `server/agent/orchestrator.py` | 103-199 | Greenfield project creation |
| `server/agent/orchestrator.py` | 201-332 | Brownfield project creation |
| `server/agent/orchestrator.py` | 534-585 | Session 0 initialization |
| `server/agent/orchestrator.py` | 587-802 | Coding sessions auto-continue loop |
| `server/agent/codebase_import.py` | 161-562 | Import and analyze codebases |
| `server/agent/intervention.py` | 47-146 | Blocker detection |
| `server/agent/session_manager.py` | 126-198 | Pause session with DB persistence |
| `web-ui/src/components/InterventionDashboard.tsx` | 1-245 | Intervention UI |
| `web-ui/src/components/CompletionDashboard.tsx` | 1-312 | Completion celebration UI |
| `docs/example-specs.md` | 94-127 | Multi-file spec guide |
| `docs/ai-spec-generation.md` | 70-144 | AI spec generation documentation |
