---
date: 2026-02-13T00:00:00Z
git_commit: 0754709
branch: main
repository: yokeflow2
topic: "Side-by-Side Comparison: YokeFlow 2, Archon (Remote Coding Agent), PRP-Agentic-SDLC"
tags: [research, comparison, architecture, yokeflow2, archon, prp-agentic-sdlc]
status: complete
last_updated: 2026-02-13
---

# Research: Three-Project Side-by-Side Comparison

**Date**: 2026-02-13
**Git Commit**: 0754709
**Branch**: main
**Repository**: yokeflow2

## Research Question

Build a comprehensive side-by-side comparison of how three projects work and how they achieve the goal of building software:
1. **YokeFlow 2** (`c:\Source\TrueNorthTeams\yokeflow2`)
2. **Archon / Remote Coding Agent** (`C:\Source\TrueNorthTeams\remote-coding-agent`)
3. **PRP-Agentic-SDLC** (`C:\Source\TrueNorthTeams\PRP-agentic-sdlc`)

---

## Executive Summary

These three projects represent **three fundamentally different paradigms** for using AI to build software:

| Project | Paradigm | One-Line Summary |
|---------|----------|------------------|
| **YokeFlow 2** | **Autonomous Platform** | A full-stack platform that autonomously builds complete applications from a spec, running Claude in Docker sandboxes across multiple sessions |
| **Archon** | **Remote Control Hub** | A multi-platform gateway that lets you command AI coding assistants (Claude Code, Codex) from Telegram, Slack, Discord, or GitHub |
| **PRP-Agentic-SDLC** | **Methodology Framework** | A structured methodology implemented as Claude Code slash commands and specialized agents — no server, no database, just disciplined process |

They share a common goal — leveraging AI to build software — but diverge completely in architecture, execution model, and user interaction pattern.

---

## 1. Architecture Overview

### 1.1 YokeFlow 2 — Full-Stack Autonomous Platform

**Type**: Monolithic server application with web frontend

**Stack**: Python (FastAPI) + TypeScript (Next.js) + PostgreSQL + MCP + Docker

**Architecture Diagram**:
```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│   Next.js Web   │────▶│   FastAPI REST    │────▶│   PostgreSQL    │
│   UI (port 3000)│     │   API (port 8000) │     │   (port 5432)   │
└─────────────────┘     └──────┬───────────┘     └─────────────────┘
                               │                          ▲
                        ┌──────▼───────────┐              │
                        │   Orchestrator   │──────────────┘
                        │   (Session Mgmt) │
                        └──────┬───────────┘
                               │
                   ┌───────────▼───────────┐
                   │   Claude Code SDK     │
                   │   (in Docker sandbox) │
                   └───────────┬───────────┘
                               │
                   ┌───────────▼───────────┐
                   │   MCP Task Manager    │
                   │   (TypeScript server) │
                   └───────────────────────┘
```

**Key Files**:
- `server/agent/orchestrator.py` — Session lifecycle management (greenfield + brownfield)
- `server/agent/agent.py:100` — Core agent loop (`run_agent_session()`)
- `server/api/app.py` — FastAPI with 60+ endpoints
- `server/database/operations.py` — PostgreSQL abstraction (async)
- `mcp-task-manager/src/index.ts` — MCP server with 15+ tools
- `schema/postgresql/schema.sql` — 2,500-line schema (19 tables, 17 views)

**Module Structure** (44 Python files in 11 modules):
```
server/
├── agent/          # Session orchestration & lifecycle
├── api/            # REST API & WebSocket
├── database/       # PostgreSQL layer
├── client/         # Claude SDK, Playwright, prompts
├── quality/        # 8-phase quality system
├── verification/   # Task/epic verification
├── sandbox/        # Docker management
├── utils/          # Config, logging, errors, security
└── coverage/       # Test coverage analysis
```

---

### 1.2 Archon (Remote Coding Agent) — Multi-Platform Gateway

**Type**: Monorepo microservices with platform adapters

**Stack**: Bun + TypeScript + Hono + PostgreSQL/SQLite

**Architecture Diagram**:
```
┌────────────┐  ┌────────────┐  ┌────────────┐  ┌────────────┐
│  Telegram   │  │   Slack    │  │  Discord   │  │   GitHub   │
│  Adapter    │  │  Adapter   │  │  Adapter   │  │  Adapter   │
└──────┬──────┘  └──────┬─────┘  └─────┬──────┘  └──────┬─────┘
       │                │               │                │
       └────────────────┴───────┬───────┴────────────────┘
                                │
                    ┌───────────▼───────────┐
                    │   Orchestrator Core   │
                    │ (conversation routing)│
                    └───────────┬───────────┘
                                │
              ┌─────────────────┼─────────────────┐
              │                 │                  │
    ┌─────────▼──────┐  ┌──────▼──────┐  ┌───────▼──────┐
    │  Claude Code   │  │  Codex SDK  │  │  Workflow    │
    │  SDK Client    │  │  Client     │  │  Engine      │
    └─────────┬──────┘  └──────┬──────┘  └───────┬──────┘
              │                │                  │
              └────────────────┴──────────────────┘
                                │
                    ┌───────────▼───────────┐
                    │   Git Worktree        │
                    │   (per conversation)  │
                    └───────────────────────┘
```

**Key Files**:
- `packages/core/src/orchestrator/orchestrator.ts:134-193` — Isolation environment resolution (worktrees, branches, directories)
- `packages/core/src/types/index.ts:119-154` — `IPlatformAdapter` interface (the adapter contract)
- `packages/core/src/types/index.ts:173-186` — `IAssistantClient` interface (AI client contract)
- `packages/server/src/index.ts` — Hono HTTP server + adapter initialization
- `packages/server/src/adapters/` — Telegram, Slack, Discord, GitHub adapter implementations
- `packages/core/src/clients/claude.ts:38-100` — Claude auth (API key or OAuth)
- `packages/core/src/workflows/types.ts:64-91` — Workflow definition types
- `.archon/workflows/defaults/archon-fix-github-issue.yaml` — Example YAML workflow with parallel steps
- `migrations/000_combined.sql` — Database schema (5 core tables)

**Package Structure** (Bun workspace monorepo):
```
packages/
├── cli/            # @archon/cli — Command-line interface
├── core/           # @archon/core — Orchestrator, clients, workflows
│   ├── clients/    # Claude Code SDK, Codex SDK clients
│   ├── orchestrator/ # Conversation routing + environment isolation
│   └── workflows/  # YAML-based workflow engine
└── server/         # @archon/server — Hono HTTP + platform adapters
    └── adapters/   # Telegram, Slack, Discord, GitHub
```

---

### 1.3 PRP-Agentic-SDLC — Methodology as Code

**Type**: Not an application — a methodology framework implemented as Claude Code extensions

**Stack**: Markdown + Bash + Claude Code slash commands + specialized agents

**Architecture Diagram**:
```
┌─────────────────────────────────────────────────┐
│                 Claude Code CLI                  │
│                                                  │
│  ┌──────────────────────────────────────────┐   │
│  │         Slash Commands (13)               │   │
│  │  /prp-plan  /prp-implement  /prp-ralph   │   │
│  │  /prp-prd   /prp-review    /prp-debug    │   │
│  │  /prp-codebase-question    /prp-issue-*  │   │
│  └──────────────────┬───────────────────────┘   │
│                     │                            │
│  ┌──────────────────▼───────────────────────┐   │
│  │       Specialized Agents (11)             │   │
│  │  codebase-explorer   codebase-analyst     │   │
│  │  code-reviewer       code-simplifier      │   │
│  │  type-design-analyzer  comment-analyzer   │   │
│  │  docs-impact-agent   web-researcher       │   │
│  │  pr-test-analyzer    silent-failure-hunter │   │
│  └──────────────────┬───────────────────────┘   │
│                     │                            │
│  ┌──────────────────▼───────────────────────┐   │
│  │       File-Based State (Markdown)         │   │
│  │  .claude/PRPs/plans/    (plans)           │   │
│  │  .claude/PRPs/research/ (research)        │   │
│  │  .claude/PRPs/reviews/  (reviews)         │   │
│  │  prp-ralph.state.md     (loop state)      │   │
│  └──────────────────────────────────────────┘   │
│                                                  │
│  ┌──────────────────────────────────────────┐   │
│  │       Ralph Loop (Autonomous Execution)   │   │
│  │  Stop hook → Check state → Continue/Stop  │   │
│  └──────────────────────────────────────────┘   │
└─────────────────────────────────────────────────┘
```

**Key Files**:
- `.claude/commands/prp-core/prp-plan.md` — Plan creator (~30KB, most complex command)
- `.claude/commands/prp-core/prp-implement.md` — Plan executor with validation loops
- `.claude/commands/prp-core/prp-ralph.md` — Autonomous loop controller
- `.claude/commands/prp-core/prp-prd.md` — Interactive PRD generator
- `.claude/agents/codebase-explorer.md` — File/pattern finder agent
- `.claude/agents/codebase-analyst.md` — Data flow tracer agent
- `.claude/hooks/prp-ralph-stop.sh` — Bash stop hook for Ralph loop continuation
- `.claude/skills/prp-core-runner/SKILL.md` — Full workflow orchestrator skill
- `.claude-plugin/marketplace.json` — Plugin distribution manifest
- `CLAUDE.md` — Project guidance with PRP methodology definition

**Directory Structure**:
```
.claude/
├── commands/prp-core/    # 13 slash commands (markdown prompts)
├── agents/               # 11 specialized agent definitions
├── hooks/                # Ralph stop hook (bash)
├── skills/               # Plugin skills
├── PRPs/                 # File-based state
│   ├── plans/            # Implementation plans
│   ├── research/         # Research documents
│   └── reviews/          # Review artifacts
└── settings.json         # Agent configuration
```

---

## 2. How Each Project Builds Software

### 2.1 YokeFlow 2 — Fully Autonomous Pipeline

**Workflow: Greenfield (New App)**:
```
User writes app_spec.txt
       │
       ▼
Session 0 (Claude Opus)
  ├── Reads spec
  ├── Creates epics/tasks/tests in PostgreSQL
  ├── Runs init.sh (scaffold project)
  └── Saves roadmap
       │
       ▼
Sessions 1+ (Claude Sonnet) — auto-loop
  ├── Get next task (via MCP: get_next_task)
  ├── Implement in Docker sandbox
  ├── Run tests
  ├── Browser verify (Playwright)
  ├── Update task status (via MCP: update_task_status)
  ├── Git commit
  └── Auto-continue to next session
       │
       ▼
Quality Gates (after each session)
  ├── Phase 1: Quick metrics (zero-cost)
  ├── Phase 2: Deep AI review (if quality low)
  └── Phase 3: Dashboard visibility
       │
       ▼
Completion Review
  └── Spec parser + requirement matcher + Claude review
```

**Workflow: Brownfield (Existing Codebase)**:
```
User provides GitHub URL or local path
       │
       ▼
Import Phase
  ├── Clone/copy to generations/ directory
  ├── Analyze codebase (20+ languages, 15+ frameworks)
  ├── Create feature branch (yokeflow/*)
  └── Run existing tests (baseline)
       │
       ▼
Session 0 (Claude Opus)
  ├── Reads change_spec.md + codebase analysis
  ├── Creates SCOPED epics/tasks (modification-focused)
  └── Preserves existing architecture awareness
       │
       ▼
Sessions 1+ (same as greenfield, but on feature branch)
  └── Rollback available via API: POST /api/projects/{id}/rollback
```

**Key Mechanisms**:
- **Task Management**: MCP server provides 15+ structured tools (e.g., `get_next_task`, `update_task_status`, `create_epic`)
- **Isolation**: Docker sandbox per session with Playwright for browser testing
- **State**: PostgreSQL with 19 tables (epics → tasks → tests hierarchy)
- **Recovery**: Session checkpointing (`server/agent/checkpoint.py`) + intervention system (`server/agent/session_manager.py`)
- **Prompt System**: Two prompt files — `prompts/initializer_prompt.md` (Session 0) and `prompts/coding_prompt_docker.md` (Sessions 1+)

---

### 2.2 Archon — Remote-Triggered AI Coding

**Workflow: Message-Triggered**:
```
User sends message from any platform
(Telegram / Slack / Discord / GitHub)
       │
       ▼
Platform Adapter receives message
  ├── Telegram: Bot API webhook/polling
  ├── Slack: Socket Mode events
  ├── Discord: Gateway events
  └── GitHub: Webhook events (issues, PRs, comments)
       │
       ▼
Orchestrator resolves context
  ├── Maps message → conversation
  ├── Resolves isolation environment
  │   ├── Git worktree (per conversation)
  │   ├── Branch checkout
  │   └── Or directory-based isolation
  └── Selects AI client (Claude Code SDK or Codex SDK)
       │
       ▼
AI Client executes in isolated environment
  ├── Claude Code: Uses Claude SDK with system prompt
  │   ├── Auth via API key or OAuth (claude.ts:38-100)
  │   └── Streams responses back to platform
  ├── OR Codex: Uses OpenAI Codex SDK
  └── Changes happen in the worktree/branch
       │
       ▼
Response sent back to user's platform
  └── User can continue the conversation
```

**Workflow: YAML Workflows**:
```
User triggers workflow (or auto-triggered via GitHub event)
       │
       ▼
Workflow Engine loads YAML definition
  ├── Steps can be sequential or parallel
  ├── Each step specifies:
  │   ├── assistant: claude | codex
  │   ├── model: specific model ID
  │   ├── prompt: instruction text
  │   └── tools: allowed tool list
  └── Parallel steps run concurrently
       │
       ▼
Example: archon-fix-github-issue.yaml
  ├── Step 1: Investigate issue (Claude, read-only tools)
  ├── Step 2: Implement fix (Claude, full tool access)
  ├── Step 3 (parallel):
  │   ├── Agent A: Review code quality
  │   └── Agent B: Review test coverage
  └── Step 4: Create PR with findings
```

**Key Mechanisms**:
- **Multi-Platform**: Single codebase serves Telegram, Slack, Discord, GitHub via adapter pattern (`IPlatformAdapter` interface at `packages/core/src/types/index.ts:119-154`)
- **Isolation**: Git worktrees per conversation (`orchestrator.ts:134-193` — `resolveIsolationEnvironment`)
- **State**: PostgreSQL or SQLite (5 core tables: `conversations`, `messages`, `users`, `projects`, `conversation_projects`)
- **Workflow Engine**: YAML-defined multi-step workflows with parallel execution support
- **Multi-AI**: Supports both Claude Code SDK and Codex SDK via `IAssistantClient` interface (`packages/core/src/types/index.ts:173-186`)

---

### 2.3 PRP-Agentic-SDLC — Structured Methodology

**Workflow: Full PRP Lifecycle**:
```
Step 1: Define Requirements
  └── /prp-prd → Interactive PRD generation
       ├── Asks clarifying questions
       ├── Produces structured PRD document
       └── Saves to .claude/PRPs/plans/
       │
Step 2: Plan Implementation
  └── /prp-plan → Comprehensive implementation plan
       ├── Spawns codebase-explorer to find relevant code
       ├── Spawns codebase-analyst to trace data flows
       ├── Designs step-by-step implementation
       ├── Identifies critical files and trade-offs
       └── Saves plan to .claude/PRPs/plans/
       │
Step 3: Execute Plan
  └── /prp-implement → Execute with validation loops
       ├── Reads the plan file
       ├── Implements each step sequentially
       ├── Runs validation after each step
       ├── Spawns review agents for quality checks
       └── Marks plan steps as completed
       │
Step 4 (Optional): Autonomous Loop
  └── /prp-ralph → Start autonomous execution
       ├── Writes state to prp-ralph.state.md
       ├── Stop hook (.claude/hooks/prp-ralph-stop.sh)
       │   checks state file on each Claude Code exit
       ├── If incomplete → auto-restarts Claude Code
       └── If all validations pass → stops loop
       │
Step 5: Review
  └── /prp-review → Comprehensive code review
       ├── Spawns parallel review agents:
       │   ├── code-reviewer (guidelines compliance)
       │   ├── code-simplifier (clarity)
       │   ├── pr-test-analyzer (test coverage)
       │   ├── silent-failure-hunter (error handling)
       │   ├── type-design-analyzer (type quality)
       │   ├── comment-analyzer (comment accuracy)
       │   └── docs-impact-agent (documentation)
       └── Posts findings to GitHub PR
```

**Key Mechanisms**:
- **No Infrastructure**: Runs entirely within Claude Code CLI — no server, no database, no Docker
- **State**: Markdown files in `.claude/PRPs/` + git for version control
- **Agents**: 11 specialized agents spawned via Claude Code's `Task` tool for parallel research/analysis
- **Ralph Loop**: Autonomous execution via bash stop hook — when Claude Code exits, the hook checks `prp-ralph.state.md` and restarts if work remains
- **Distribution**: Published as a Claude Code plugin via `.claude-plugin/marketplace.json`
- **PRP Concept**: PRD (requirements) + curated codebase intelligence + agent instructions + runbook = Plan-Reality-Proof

---

## 3. Comparative Analysis

### 3.1 Core Philosophy

| Dimension | YokeFlow 2 | Archon | PRP-Agentic-SDLC |
|-----------|-----------|--------|-------------------|
| **Core idea** | "Give me a spec, I'll build the whole app" | "Control your AI coder from anywhere" | "Structured methodology makes AI coding reliable" |
| **Human role** | Write spec, monitor dashboard, intervene if stuck | Send messages, review results, guide conversations | Invoke commands, review plans, approve steps |
| **AI role** | Autonomous end-to-end builder | Tool that executes on command | Structured partner following methodology |
| **Metaphor** | Factory assembly line | Remote control | Playbook / SOP |

### 3.2 Architecture Type

| Dimension | YokeFlow 2 | Archon | PRP-Agentic-SDLC |
|-----------|-----------|--------|-------------------|
| **Type** | Full-stack platform | Multi-platform gateway | CLI extension framework |
| **Language** | Python + TypeScript | TypeScript (Bun) | Markdown + Bash |
| **Database** | PostgreSQL (19 tables, 17 views) | PostgreSQL or SQLite (5 tables) | None (file-based) |
| **API** | FastAPI (60+ endpoints) | Hono HTTP server | None |
| **Frontend** | Next.js Web UI | Platform UIs (Telegram, Slack, etc.) | Terminal (Claude Code) |
| **Deployment** | Docker Compose (multi-container) | Docker Compose (multi-profile) | No deployment needed |

### 3.3 Execution Model

| Dimension | YokeFlow 2 | Archon | PRP-Agentic-SDLC |
|-----------|-----------|--------|-------------------|
| **Trigger** | API call or Web UI "Start" button | Message from any platform | User invokes `/prp-*` command |
| **Autonomy** | Fully autonomous (multi-session) | Per-message response (workflow can chain) | Semi-autonomous (Ralph loop) |
| **Session model** | Multi-session (auto-continue) | Single conversation thread | Single Claude Code session (Ralph restarts) |
| **Concurrency** | One task at a time per project | Multiple conversations across platforms | One plan at a time |
| **Continuation** | Automatic via orchestrator loop | User sends next message (or workflow chains) | Ralph stop hook restarts Claude Code |

### 3.4 Task Management

| Dimension | YokeFlow 2 | Archon | PRP-Agentic-SDLC |
|-----------|-----------|--------|-------------------|
| **Task source** | AI generates from spec (Session 0) | User messages or GitHub events | AI generates in `/prp-plan` |
| **Task storage** | PostgreSQL (epics → tasks → tests) | Database (conversations → messages) | Markdown plan files |
| **Task tracking** | MCP tools (15+) + database views | Conversation state in DB | Checkboxes in plan markdown |
| **Progress visibility** | Web UI dashboard + API endpoints | Platform-specific (Telegram messages, etc.) | Terminal output + file state |
| **Task granularity** | Epic → Task → Test (3-tier hierarchy) | Message → Response (flat) | Plan → Step → Validation (in markdown) |

### 3.5 Code Isolation & Safety

| Dimension | YokeFlow 2 | Archon | PRP-Agentic-SDLC |
|-----------|-----------|--------|-------------------|
| **Isolation** | Docker sandbox per session | Git worktree per conversation | None (runs in user's repo) |
| **Security** | Command blocklist (`server/utils/security.py`) | Worktree isolation | Claude Code's built-in permissions |
| **Rollback** | API endpoint: `POST /api/projects/{id}/rollback` | Git branch reset | `git reset` (manual) |
| **Brownfield safety** | Copy to `generations/`, feature branch, regression tests | Worktree = separate directory | Git branch (user manages) |

### 3.6 AI Models & Clients

| Dimension | YokeFlow 2 | Archon | PRP-Agentic-SDLC |
|-----------|-----------|--------|-------------------|
| **Planning model** | Claude Opus (Session 0) | User-specified per workflow step | Claude (whatever Claude Code uses) |
| **Coding model** | Claude Sonnet (Sessions 1+) | Claude Code SDK or Codex SDK | Claude (whatever Claude Code uses) |
| **Model switching** | Configurable in `.yokeflow.yaml` | Per-step in YAML workflow | Not configurable (inherits from CLI) |
| **Multi-model** | Yes (Opus + Sonnet) | Yes (Claude + Codex, per step) | No (single model) |
| **Prompt management** | Markdown files in `prompts/` | Inline in YAML workflows + system prompt | Markdown command files (~30KB each) |

### 3.7 Quality & Review

| Dimension | YokeFlow 2 | Archon | PRP-Agentic-SDLC |
|-----------|-----------|--------|-------------------|
| **Quality system** | 8-phase system (metrics → gates → reviews → prompts) | None built-in | 11 specialized review agents |
| **Testing** | Automated (in Docker sandbox) | None built-in | Validation loops in `/prp-implement` |
| **Browser testing** | Playwright in Docker | Not built-in | Not built-in |
| **Code review** | AI-powered deep reviews (Phase 2) | Workflow step can add reviewers | 7 parallel review agents per PR |
| **Completion check** | Spec parser + requirement matcher | Not built-in | Plan checkbox verification |

### 3.8 Project Suitability

| Scenario | YokeFlow 2 | Archon | PRP-Agentic-SDLC |
|----------|-----------|--------|-------------------|
| **Build complete app from scratch** | Excellent (designed for this) | Poor (not its purpose) | Good (with Ralph loop) |
| **Fix a GitHub issue** | Overkill | Good (GitHub adapter) | Excellent (`/prp-issue-investigate` → `/prp-issue-fix`) |
| **Modify existing codebase** | Good (brownfield support) | Good (worktree isolation) | Excellent (methodology-first) |
| **Team collaboration** | Good (Web UI, API) | Excellent (multi-platform) | Limited (single developer) |
| **CI/CD integration** | Planned (future) | Good (GitHub webhooks) | Limited (CLI-based) |
| **Multiple platforms** | Web UI only | Telegram, Slack, Discord, GitHub | Terminal only |

---

## 4. Infrastructure Requirements

| Requirement | YokeFlow 2 | Archon | PRP-Agentic-SDLC |
|-------------|-----------|--------|-------------------|
| **Docker** | Required (sandbox + compose) | Required (compose) | Not required |
| **Database** | PostgreSQL (required) | PostgreSQL or SQLite | Not required |
| **Node.js/Bun** | Node.js (MCP server + Web UI) | Bun (runtime) | Not required |
| **Python** | Required (server) | Not required | Not required |
| **Claude API key** | Required | Required (or OAuth) | Required (via Claude Code) |
| **Setup complexity** | High (Docker + PostgreSQL + build MCP + env vars) | Medium (Docker Compose + env vars) | Low (install plugin) |
| **Estimated setup time** | 15-30 minutes | 10-20 minutes | < 5 minutes |

---

## 5. Data Model Comparison

### YokeFlow 2: 19 Tables + 17 Views
Core hierarchy: `projects` → `epics` → `tasks` → `tests`
Supporting: `sessions`, `session_quality_checks`, `paused_sessions`, `intervention_actions`, `session_checkpoints`, `checkpoint_recoveries`, `task_verifications`, `epic_validations`, `generated_tests`
Schema: `schema/postgresql/schema.sql` (2,500 lines)

### Archon: 5 Core Tables
Flat structure: `conversations`, `messages`, `users`, `projects`, `conversation_projects`
Schema: `migrations/000_combined.sql`

### PRP-Agentic-SDLC: No Database
All state in markdown files:
- `.claude/PRPs/plans/*.md` — Implementation plans
- `.claude/PRPs/research/*.md` — Research documents
- `.claude/PRPs/reviews/*.md` — Review artifacts
- `.claude/prp-ralph.state.md` — Ralph loop state

---

## 6. Extensibility & Distribution

| Dimension | YokeFlow 2 | Archon | PRP-Agentic-SDLC |
|-----------|-----------|--------|-------------------|
| **Adding new capabilities** | New Python modules + API routes + DB migrations | New adapters or workflow YAML | New slash commands or agents (markdown) |
| **Plugin system** | Not built-in | Platform adapters (interface-based) | Claude Code plugin marketplace |
| **Distribution** | Git clone + Docker setup | Git clone + Docker setup | `claude plugin install` |
| **Custom workflows** | Modify prompts in `prompts/` | Write YAML workflow files | Write new command `.md` files |
| **Effort to extend** | Medium-High (Python + SQL + TypeScript) | Medium (TypeScript, implement interface) | Low (write markdown) |

---

## 7. Strengths & Trade-offs

### YokeFlow 2
**Strengths**:
- Complete end-to-end autonomous pipeline — from spec to running application
- Robust state management (PostgreSQL, 19 tables)
- Production hardening (retry logic, checkpointing, intervention system)
- 8-phase quality system with browser testing
- Brownfield support with codebase analysis and safe rollback
- Web UI for monitoring and control

**Trade-offs**:
- Heavyweight infrastructure (Docker + PostgreSQL + multiple services)
- Longer setup time
- Designed for complete projects, not quick fixes
- Single-user oriented (no multi-platform access)

### Archon (Remote Coding Agent)
**Strengths**:
- Access AI coding from any platform (Telegram, Slack, Discord, GitHub)
- Git worktree isolation per conversation (safe parallel work)
- YAML workflow engine with parallel step support
- Multi-AI support (Claude Code + Codex)
- Low-friction interaction (just send a message)
- Team-friendly (shared platform channels)

**Trade-offs**:
- No built-in quality system or testing
- No built-in task planning or roadmap generation
- Each conversation is relatively independent
- Relies on AI client's built-in capabilities for code quality

### PRP-Agentic-SDLC
**Strengths**:
- Zero infrastructure needed — works anywhere Claude Code runs
- 11 specialized agents for comprehensive code review
- Lightweight distribution (Claude Code plugin)
- Methodology-first approach ensures structured thinking
- Extremely low barrier to entry
- Most flexible — works on any existing project immediately

**Trade-offs**:
- Terminal-only interaction
- Single developer workflow
- No persistent state across sessions (beyond files)
- Ralph loop is a creative workaround, not a robust orchestration layer
- No built-in browser testing or sandbox isolation

---

## 8. Summary: Choosing the Right Tool

| If you want to... | Use |
|-------------------|-----|
| Build a complete app from a specification with no coding | **YokeFlow 2** |
| Control AI coding from Telegram/Slack/Discord | **Archon** |
| Follow a structured methodology for implementing features | **PRP-Agentic-SDLC** |
| Have comprehensive quality gates and browser testing | **YokeFlow 2** |
| Fix GitHub issues from your phone | **Archon** |
| Get thorough code reviews with specialized agents | **PRP-Agentic-SDLC** |
| Work on brownfield projects with safety guarantees | **YokeFlow 2** (rollback API) or **Archon** (worktrees) |
| Minimal setup, maximum speed | **PRP-Agentic-SDLC** |
| Multi-person team collaboration | **Archon** |

These three projects are **complementary rather than competing**. A team could realistically use PRP-Agentic-SDLC for daily development methodology, Archon for remote access and team coordination, and YokeFlow 2 for building complete new applications autonomously.

---

## Code References

| Project | File | Description |
|---------|------|-------------|
| YokeFlow 2 | `server/agent/orchestrator.py` | Session lifecycle (greenfield + brownfield) |
| YokeFlow 2 | `server/agent/agent.py:100` | Core agent loop |
| YokeFlow 2 | `server/api/app.py` | FastAPI (60+ endpoints) |
| YokeFlow 2 | `server/database/operations.py` | PostgreSQL abstraction |
| YokeFlow 2 | `schema/postgresql/schema.sql` | Database schema (2,500 lines) |
| YokeFlow 2 | `mcp-task-manager/src/index.ts` | MCP server (15+ tools) |
| YokeFlow 2 | `server/agent/codebase_import.py` | Brownfield import & analysis |
| YokeFlow 2 | `server/agent/checkpoint.py` | Session checkpointing |
| YokeFlow 2 | `server/quality/metrics.py` | Quality Phase 1 (quick checks) |
| Archon | `packages/core/src/types/index.ts:119-154` | IPlatformAdapter interface |
| Archon | `packages/core/src/types/index.ts:173-186` | IAssistantClient interface |
| Archon | `packages/core/src/orchestrator/orchestrator.ts:134-193` | Isolation environment resolution |
| Archon | `packages/server/src/adapters/` | Platform adapter implementations |
| Archon | `packages/core/src/clients/claude.ts:38-100` | Claude auth modes |
| Archon | `packages/core/src/workflows/types.ts:64-91` | Workflow definition types |
| Archon | `.archon/workflows/defaults/archon-fix-github-issue.yaml` | Example multi-step workflow |
| Archon | `migrations/000_combined.sql` | Database schema (5 tables) |
| PRP | `.claude/commands/prp-core/prp-plan.md` | Plan creator (~30KB) |
| PRP | `.claude/commands/prp-core/prp-implement.md` | Plan executor with validation |
| PRP | `.claude/commands/prp-core/prp-ralph.md` | Autonomous loop controller |
| PRP | `.claude/agents/codebase-explorer.md` | File/pattern finder agent |
| PRP | `.claude/agents/codebase-analyst.md` | Data flow tracer agent |
| PRP | `.claude/hooks/prp-ralph-stop.sh` | Ralph stop hook |
| PRP | `.claude-plugin/marketplace.json` | Plugin distribution manifest |

---

## Open Questions

- How does Archon's YAML workflow engine handle failure/retry compared to YokeFlow 2's checkpoint system?
- Could PRP-Agentic-SDLC's specialized review agents be integrated into YokeFlow 2's quality system?
- What would a combined workflow look like — PRP for methodology, Archon for access, YokeFlow for execution?
- How do the three projects compare in actual output quality for the same specification?

---

## Follow-up

To dig deeper into any specific area:
- `/prp-codebase-question --follow-up How does Archon's workflow engine compare to YokeFlow's orchestrator in detail?`
- `/prp-codebase-question --follow-up What are the exact prompt engineering approaches across all three projects?`
- `/prp-codebase-question --web What are industry comparisons for these three paradigms?`
