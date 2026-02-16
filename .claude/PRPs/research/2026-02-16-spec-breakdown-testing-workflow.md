---
date: 2026-02-16T00:00:00Z
git_commit: 0754709
branch: main
repository: yokeflow2
topic: "How YokeFlow breaks down app specs into chunks, builds them, and handles testing at each phase"
tags: [research, codebase, orchestrator, testing, prompts, workflow, verification]
status: complete
last_updated: 2026-02-16
---

# Research: Spec Breakdown, Build Workflow, and Testing Strategy

**Date**: 2026-02-16
**Git Commit**: 0754709
**Branch**: main
**Repository**: yokeflow2

## Research Question

How does YokeFlow break down a full application spec into chunks and what workflow does it follow to build those chunks? Specifically: how does the system create tests (unit, integration, e2e), where does each type of testing occur, and what prompts drive each phase?

## Summary

YokeFlow uses a **two-phase autonomous workflow**: Session 0 (planning) reads the user's specification and creates a three-tier hierarchy of **epics -> tasks -> test requirements** in PostgreSQL. Sessions 1+ (coding) pick up tasks one at a time, implement them, verify test requirements using the appropriate method (browser, curl, build commands, etc.), and mark them complete. Tests are stored as **verification requirements** (not executable test code) -- the coding agent decides HOW to verify each requirement based on its type. Quality gates, epic re-testing, and a review system provide additional validation layers. Seven prompt files (2,332 total lines) drive the agent's behavior across all phases.

## Detailed Findings

### 1. Spec Breakdown: How the App Spec Becomes Buildable Chunks

#### 1.1 Input Formats

**Greenfield projects** use `app_spec.txt` -- a free-form application specification the user writes describing what to build. The orchestrator reads it at `server/agent/orchestrator.py:97-103`.

**Brownfield projects** use `change_spec.md` -- a scoped description of modifications to make to an existing codebase. Read at `server/agent/orchestrator.py:215-222`. The codebase is first imported and analyzed by `server/agent/codebase_import.py:248-398`, which detects languages, frameworks, test systems, and architecture patterns.

#### 1.2 Session 0: Planning Phase

The orchestrator (`server/agent/orchestrator.py:82-169`) creates a project record in PostgreSQL, then launches a Claude session with the **initializer prompt** and the spec content injected via `system_prompt = initializer_prompt.format(app_spec=spec_content, project_name=project_name)` (`orchestrator.py:320-331`).

The initializer prompt instructs Claude to create the three-tier hierarchy using MCP tools:

| MCP Tool | What It Creates | Database Table |
|----------|----------------|----------------|
| `create_epic` | High-level feature areas (15-25 for greenfield, 5-15 for brownfield) | `epics` (`schema/postgresql/schema.sql:12-26`) |
| `expand_epic` / `create_task` | Detailed implementation tasks (100-400 total) | `tasks` (`schema.sql:28-47`) |
| `create_task_test` | Per-task verification requirements (1-3 per task) | `task_tests` (`schema.sql:254-291`) |
| `create_epic_test` | Per-epic integration requirements (1-2 per epic) | `epic_tests` |

**Database hierarchy**: `projects` -> `epics` -> `tasks` -> `task_tests` and `epics` -> `epic_tests`. Foreign keys with CASCADE deletes maintain referential integrity (`schema.sql:30`, `schema.sql:50`).

#### 1.3 Epic Structure

Epics represent major feature areas. The greenfield initializer (`prompts/initializer_prompt.md:61-111`) guides Claude to follow common patterns:

1. Project foundation & database setup (always first)
2. API/backend integration
3. Core UI components
4. Main feature areas (from the spec)
5. ...
6. Performance & polish (always last)

Epics have fields for `title`, `description`, `acceptance_criteria`, `technical_details`, `dependencies` (array of epic titles), and `status` (planned/in_progress/completed/blocked).

**Brownfield difference** (`prompts/initializer_prompt_brownfield.md:99-131`): Epics are scoped to requested changes only, not the entire application. They reference specific existing files to modify and note regression risks.

#### 1.4 Task Structure

Tasks belong to epics and represent individual implementation units. Each task has `title`, `description`, `acceptance_criteria`, `technical_approach`, `dependencies` (array of task titles), `order_num`, and `status`.

The `v_next_task` view (`schema.sql:158-196`) selects the next available task by checking that all dependencies are completed, the parent epic isn't blocked, and ordering by `order_num` then `created_at`.

#### 1.5 Dependency Resolution

Tasks declare dependencies by task title in a `TEXT[]` array. The `v_next_task` view resolves dependencies with a SQL subquery:

```sql
-- schema/postgresql/schema.sql:168-175
CASE
    WHEN t.dependencies IS NULL OR array_length(t.dependencies, 1) IS NULL THEN true
    WHEN t.dependencies IS NOT NULL THEN (
        SELECT bool_and(dep_task.status = 'completed')
        FROM tasks dep_task
        WHERE dep_task.title = ANY(t.dependencies)
    )
    ELSE false
END as dependencies_met
```

### 2. Build Workflow: How Tasks Get Implemented

#### 2.1 Session 1+ Coding Loop

After Session 0 completes, the orchestrator auto-continues to Session 1 (`orchestrator.py:373-405`). Each coding session:

1. **Loads the coding prompt** -- `prompts/coding_prompt_docker.md` (767 lines) for Docker mode, or `prompts/coding_prompt_local.md` (469 lines) for local mode. Brownfield projects prepend `prompts/coding_preamble_brownfield.md` (25 lines).

2. **Agent gets next task** -- Calls `mcp__task-manager__get_next_task` which queries `v_next_task` (`mcp-task-manager/src/index.ts:83-137`).

3. **Agent starts the task** -- Calls `start_task` to set status to `in_progress` and record the session number (`mcp-task-manager/src/index.ts:394-431`).

4. **Agent implements the task** -- Uses file tools (Read/Write/Edit on host) and `bash_docker` (commands in container) to write code.

5. **Agent verifies test requirements** -- Calls `get_task_tests` to retrieve requirements, verifies each one, records results with `update_task_test_result`.

6. **Agent completes the task** -- Calls `update_task_status` with `done: true` (`mcp-task-manager/src/index.ts:491-548`).

7. **Epic completion check** -- When all tasks in an epic are done, agent verifies epic integration tests and triggers epic re-testing.

8. **Auto-continue** -- Orchestrator checks for more tasks (`orchestrator.py:373-405`). If found and `auto_continue` is true, waits `auto_continue_delay` seconds and starts the next session.

#### 2.2 Session Termination

Sessions end when:
- Claude returns `stop_reason == "end_turn"` (`agent.py:145-149`)
- Max iterations reached (`agent.py:151-157`)
- No more tasks available (all tasks completed or blocked)

### 3. Testing System: How Tests Are Created, Executed, and Verified

#### 3.1 Test Creation During Session 0

The initializer prompt instructs Claude to create test requirements with specific categories and types.

**Task Test Categories** (`prompts/initializer_prompt.md:164-168`, `mcp-task-manager/src/index.ts:356-360`):
- `functional` -- Core functionality (happy path)
- `style` -- UI/UX consistency
- `accessibility` -- A11y compliance
- `performance` -- Load/speed tests

**Task Test Types** (`prompts/initializer_prompt.md:170-174`, `mcp-task-manager/src/index.ts:361-365`):
- `unit` -- Isolated component/function tests
- `api` -- API endpoint tests
- `browser` -- UI interaction tests
- `database` -- Data integrity tests
- `integration` -- Multi-component tests

**Epic Test Types** (`mcp-task-manager/src/index.ts:502-505`):
- `integration` -- Cross-task integration tests
- `e2e` -- End-to-end workflow tests
- `workflow` -- Complete user workflow tests

**Expected test volumes** (`prompts/initializer_prompt.md:284-303`):
- Greenfield: 250-800 test requirements total
- Brownfield: Fewer but includes regression tests for existing functionality

#### 3.2 Requirement-Based Testing (NOT Executable Test Code)

A critical design decision: tests stored in the database are **verification requirements**, not executable test scripts. Each test requirement contains:

| Field | Purpose |
|-------|---------|
| `description` | What this test verifies |
| `requirements` | What to verify (not how) |
| `success_criteria` | Clear pass/fail criteria |
| `steps` | Array of verification steps |
| `category` | functional/style/accessibility/performance/regression |
| `test_type` | unit/api/browser/database/integration |

The coding agent retrieves these via `get_task_tests` (`mcp-task-manager/src/index.ts:52-119`) and decides HOW to verify each one based on the test type.

#### 3.3 Unit Testing

**Where it happens**: During Sessions 1+ (coding), when the task test has `test_type: "unit"`.

**How the agent verifies** (`prompts/coding_prompt_docker.md:293-340`):
- Python: `python3 -c 'from module import func; assert func(input) == expected'`
- JavaScript: `node -e "require('./module').func()"` or `npx jest --testPathPattern=...`
- The agent may also write inline test scripts and execute them in the Docker container

**Example from prompt** (`prompts/coding_prompt_docker.md:298-307`):
```
bash_docker({ command: "python3 -c 'from app.utils import process_data; result = process_data(\"test\"); assert result'" })
```

#### 3.4 Integration Testing

**Where it happens**: At two levels:

1. **Task-level integration** -- When a task test has `test_type: "integration"`. Verified during the task's coding session using appropriate methods (API calls, import chains, etc.).

2. **Epic-level integration** -- When all tasks in an epic complete, the agent retrieves epic tests via `get_epic_tests` (`mcp-task-manager/src/index.ts:125-206`) and verifies cross-task integration. Epic tests have `key_verification_points` arrays that the agent must check one by one.

**Epic test verification flow** (`prompts/coding_prompt_docker.md:569-623`):
```
1. get_epic_tests({ epic_id, verbose: true })
2. Verify each key_verification_point
3. update_epic_test_result({ test_id, result: "passed"/"failed", verification_notes, execution_time_ms })
```

#### 3.5 End-to-End Testing

**Where it happens**: Epic-level tests with `test_type: "e2e"` or `"workflow"`.

**How the agent verifies** (`prompts/coding_prompt_docker.md:248-291`):
- Uses `agent-browser` CLI for browser-based e2e testing
- Navigates pages, clicks elements, fills forms using accessibility tree refs
- Takes screenshots saved to `yokeflow/screenshots/`
- Tests complete user workflows (e.g., register -> login -> use feature -> logout)

**Browser automation commands available**:
```
agent-browser open <url>           # Navigate
agent-browser snapshot             # Get accessibility tree with refs (@e1, @e2...)
agent-browser click <ref>          # Click element
agent-browser fill <ref> <text>    # Fill input
agent-browser screenshot <file>    # Capture screenshot
```

#### 3.6 Regression Testing (Brownfield-Specific)

**Where it happens**: Brownfield coding sessions, driven by `prompts/coding_preamble_brownfield.md:1-25`.

**How it works**:
- The brownfield initializer creates tests with `category: "regression"` for existing functionality that might be affected
- The coding preamble mandates: "Run existing tests before AND after your changes"
- If existing tests fail after changes, the agent must fix the regression before marking the task complete

#### 3.7 Epic Re-Testing (Regression Detection Across Epics)

**Where it happens**: After every 2nd epic completion (configurable), driven by `server/quality/epic_retest_manager.py:88-116`.

**Flow** (`prompts/coding_prompt_docker.md:636-684`):
1. Agent calls `trigger_epic_retest` after completing an epic
2. System selects prior epics to re-test (foundation epics prioritized)
3. Agent re-verifies selected epic test requirements
4. Agent records results with `record_epic_retest_result`
5. System detects regressions (previously passing tests now failing)
6. Results tracked in `epic_retest_runs` and `epic_stability_metrics` tables

**Priority scoring** (`server/quality/epic_retest_manager.py:185-262`):
- Foundation epics (database, auth, API) get highest priority
- Never-tested epics get +80 priority
- Low stability score (<0.60) gets +40 priority
- Stale tests (>14 days) get +30 priority

### 4. Quality System: Additional Validation Layers

#### 4.1 Quality Gates (`server/quality/gates.py:144-334`)

**Task gates** (threshold: 0.7) check:
- Test verification results (all tests passing)
- Code quality metrics
- Documentation completeness
- Security issues

**Epic gates** (threshold: 0.8, higher than task) check:
- All task gates passed
- Epic validation and integration test results
- Performance metrics

**On failure**: Quality gates create rework tasks automatically (`server/quality/gates.py:438-501`).

#### 4.2 Session Quality Reviews (`prompts/review_prompt.md:1-351`)

Deep reviews analyze completed sessions for quality and prompt improvements. The review prompt rates sessions 1-10 based on task-appropriate verification:
- UI tasks: 50+ browser operations = Excellent (9-10)
- API tasks: curl/fetch testing sufficient
- Config tasks: Build verification sufficient

#### 4.3 Project Completion Review (`prompts/completion_review_prompt.md:1-96`)

Final assessment checks requirements coverage against the original spec. Produces a verdict: COMPLETE / NEEDS_WORK / FAILED.

### 5. Prompt System: What Drives Each Phase

#### 5.1 Prompt Inventory

| Prompt File | Lines | Phase | Purpose |
|-------------|-------|-------|---------|
| `prompts/initializer_prompt.md` | 312 | Session 0 (greenfield) | Spec -> epic/task/test creation |
| `prompts/initializer_prompt_brownfield.md` | 312 | Session 0 (brownfield) | Change spec + codebase analysis -> scoped epics |
| `prompts/coding_prompt_docker.md` | 767 | Sessions 1+ (Docker) | Task implementation + test verification |
| `prompts/coding_prompt_local.md` | 469 | Sessions 1+ (local) | Task implementation (non-Docker) |
| `prompts/coding_preamble_brownfield.md` | 25 | Sessions 1+ (brownfield) | Prepended rules for modifying existing code |
| `prompts/review_prompt.md` | 351 | Post-session | Session quality analysis + prompt improvements |
| `prompts/completion_review_prompt.md` | 96 | Project end | Requirements coverage assessment |

#### 5.2 Prompt Selection Logic

`server/client/prompts.py` handles prompt loading:
- `get_initializer_prompt(project_type)` -- Returns greenfield or brownfield initializer (`prompts.py:27-43`)
- `get_coding_prompt(sandbox_type)` -- Returns Docker or local coding prompt (`prompts.py:46-65`)
- `get_brownfield_coding_preamble()` -- Returns brownfield preamble to prepend (`prompts.py:68-78`)

Runtime assembly in `server/agent/orchestrator.py:1056-1086`:
- PROJECT_ID prepended to initializer prompts
- Brownfield codebase analysis JSON appended to brownfield initializer
- Brownfield preamble prepended to coding prompts for brownfield projects

#### 5.3 How Each Prompt Drives Testing

**Initializer Prompts** (Session 0):
- Instructs agent to create test requirements with specific categories and types
- Greenfield: 250-800 test requirements expected (`initializer_prompt.md:284-303`)
- Brownfield: Includes regression test category (`initializer_prompt_brownfield.md:174-220`)
- Provides MCP tool list: `create_task_test`, `create_epic_test` (`initializer_prompt.md:21-36`)
- Explicitly forbids coding tools: `get_next_task`, `start_task` are marked FORBIDDEN

**Coding Prompts** (Sessions 1+):
- Mandatory hybrid testing workflow (`coding_prompt_docker.md:162-221`)
- Agent MUST call `get_task_tests` before marking any task complete
- Agent MUST verify each requirement and record results via `update_task_test_result`
- Verification methods by task type documented: browser, curl, python3, build commands
- Epic completion triggers `get_epic_tests` and `update_epic_test_result`
- Epic re-testing triggered via `trigger_epic_retest`
- Screenshots required for UI verification: `yokeflow/screenshots/task_<ID>_<description>.png`

**Review Prompt** (Post-session):
- Rates verification quality based on task types worked on
- Checks for appropriate testing methods (browser ops for UI, curl for API)
- Generates structured prompt improvement recommendations

**Completion Review Prompt** (Project end):
- Checks all epic tests passing
- Assesses requirements coverage percentage
- Issues COMPLETE/NEEDS_WORK/FAILED verdict

### 6. MCP Tools: The Interface Between Agent and Database

#### 6.1 Session 0 Tools (Initializer)

| Tool | Location | Purpose |
|------|----------|---------|
| `create_epic` | `mcp-task-manager/src/index.ts:248-292` | Create epic with title, description, acceptance criteria |
| `expand_epic` | `index.ts` (expands epic into tasks) | Bulk-create tasks for an epic |
| `create_task` | `index.ts:341-392` | Create individual task within an epic |
| `create_task_test` | `index.ts:347-385` | Create task test requirement |
| `create_epic_test` | `index.ts:485-527` | Create epic integration test requirement |
| `list_epics` | `index.ts` | View created epics |
| `task_status` | `index.ts` | View project progress |

#### 6.2 Session 1+ Tools (Coding)

| Tool | Location | Purpose |
|------|----------|---------|
| `get_next_task` | `index.ts:83-137` | Find next task with dependencies met |
| `start_task` | `index.ts:394-431` | Mark task in_progress, record session |
| `get_task_tests` | `index.ts:52-119` | Retrieve test requirements for a task |
| `update_task_test_result` | `index.ts:941-959` | Record test pass/fail with notes |
| `update_task_status` | `index.ts:491-548` | Mark task complete with notes |
| `get_epic_tests` | `index.ts:125-206` | Retrieve epic integration requirements |
| `update_epic_test_result` | `index.ts:961-977` | Record epic test results |
| `trigger_epic_retest` | `index.ts:570-586` | Trigger regression re-testing |
| `record_epic_retest_result` | `index.ts:588-633` | Record re-test outcomes |
| `bash_docker` | `index.ts` | Execute commands in Docker container |

## Code References

| File | Lines | Description |
|------|-------|-------------|
| `server/agent/orchestrator.py` | 82-169 | Greenfield project creation flow |
| `server/agent/orchestrator.py` | 171-253 | Brownfield project creation flow |
| `server/agent/orchestrator.py` | 255-348 | Session lifecycle (prompt loading, session type branching) |
| `server/agent/orchestrator.py` | 373-405 | Auto-continue logic between sessions |
| `server/agent/agent.py` | 38-200 | Main agent loop (message passing, tool call processing) |
| `server/agent/codebase_import.py` | 248-398 | Brownfield codebase import and analysis |
| `server/database/operations.py` | 84-100 | Project creation in PostgreSQL |
| `server/database/operations.py` | 234-282 | Next task selection with dependency check |
| `server/client/prompts.py` | 21-78 | Prompt loading and selection logic |
| `schema/postgresql/schema.sql` | 1-63 | Core tables: projects, epics, tasks |
| `schema/postgresql/schema.sql` | 158-196 | `v_next_task` view with dependency resolution |
| `schema/postgresql/schema.sql` | 254-300 | `task_tests` table (requirement-based) |
| `schema/postgresql/schema.sql` | 1780-1826 | `epic_test_failures` table (22-field failure analysis) |
| `mcp-task-manager/src/index.ts` | 52-137 | `get_task_tests` and `get_next_task` tools |
| `mcp-task-manager/src/index.ts` | 248-527 | Create tools: epic, task, task_test, epic_test |
| `mcp-task-manager/src/index.ts` | 394-602 | Update tools: task status, test results |
| `mcp-task-manager/src/database.ts` | 550-764 | Test result recording with failure tracking |
| `prompts/initializer_prompt.md` | 1-312 | Greenfield initializer (epic/task/test creation) |
| `prompts/initializer_prompt_brownfield.md` | 1-312 | Brownfield initializer (scoped changes + regression) |
| `prompts/coding_prompt_docker.md` | 1-767 | Docker coding agent (implementation + verification) |
| `prompts/coding_prompt_local.md` | 1-469 | Local coding agent |
| `prompts/coding_preamble_brownfield.md` | 1-25 | Brownfield preservation rules |
| `prompts/review_prompt.md` | 1-351 | Session quality review |
| `prompts/completion_review_prompt.md` | 1-96 | Project completion assessment |
| `server/quality/gates.py` | 144-334 | Task and epic quality gates |
| `server/quality/gates.py` | 438-501 | Rework task creation on gate failure |
| `server/quality/epic_retest_manager.py` | 88-262 | Epic re-testing trigger and priority scoring |
| `server/quality/epic_retest_manager.py` | 327-392 | Re-test result recording and regression detection |

## Architecture Documentation

### End-to-End Data Flow

```
USER INPUT
  |
  v
app_spec.txt (greenfield) OR change_spec.md + imported codebase (brownfield)
  |
  v
ORCHESTRATOR (server/agent/orchestrator.py)
  |-- Creates project record in PostgreSQL
  |-- Loads initializer prompt + injects spec content
  |
  v
SESSION 0: PLANNING (Claude + initializer prompt)
  |-- Reads spec, identifies feature areas
  |-- Calls create_epic (15-25 greenfield, 5-15 brownfield)
  |-- Calls expand_epic / create_task (100-400 tasks)
  |-- Calls create_task_test (1-3 per task, 250-800 total)
  |-- Calls create_epic_test (1-2 per epic)
  |-- All stored in PostgreSQL: epics -> tasks -> task_tests, epic_tests
  |
  v
ORCHESTRATOR: Auto-continue to Session 1
  |
  v
SESSION 1+: CODING (Claude + coding prompt)
  |-- get_next_task -> v_next_task view (dependency-aware selection)
  |-- start_task -> status = 'in_progress'
  |-- IMPLEMENT: Write code using Read/Write/Edit + bash_docker
  |-- VERIFY: get_task_tests -> verify each requirement -> update_task_test_result
  |-- COMPLETE: update_task_status -> status = 'completed'
  |
  |-- IF epic complete:
  |   |-- get_epic_tests -> verify integration requirements
  |   |-- update_epic_test_result
  |   |-- trigger_epic_retest -> re-test prior epics for regressions
  |   |-- record_epic_retest_result
  |
  v
QUALITY SYSTEM (automatic)
  |-- Task quality gates (threshold 0.7)
  |-- Epic quality gates (threshold 0.8)
  |-- On failure: create rework tasks automatically
  |
  v
ORCHESTRATOR: Check for more tasks
  |-- If tasks remain: auto-continue to next session
  |-- If all done: trigger completion review
  |
  v
COMPLETION REVIEW (Claude + completion_review_prompt.md)
  |-- Checks requirements coverage vs original spec
  |-- Verdict: COMPLETE / NEEDS_WORK / FAILED
```

### Testing Hierarchy

```
PROJECT
  |
  +-- EPIC (feature area)
  |     |
  |     +-- Epic Tests (integration/e2e/workflow)
  |     |   - Cross-task integration verification
  |     |   - key_verification_points array
  |     |   - Tracked in epic_tests table
  |     |
  |     +-- TASK (implementation unit)
  |     |     |
  |     |     +-- Task Tests (unit/api/browser/database/integration)
  |     |         - Per-task verification requirements
  |     |         - category: functional/style/accessibility/performance/regression
  |     |         - Tracked in task_tests table
  |     |         - Agent chooses HOW to verify based on test_type
  |     |
  |     +-- TASK ...
  |
  +-- EPIC ...
  |
  +-- Epic Re-testing (regression detection)
  |   - Triggered every 2nd epic completion
  |   - Prioritizes foundation epics
  |   - Tracked in epic_retest_runs + epic_stability_metrics
  |
  +-- Quality Gates (automatic)
  |   - Task gate: 0.7 threshold
  |   - Epic gate: 0.8 threshold
  |   - Creates rework tasks on failure
  |
  +-- Completion Review (final)
      - Requirements coverage assessment
      - COMPLETE / NEEDS_WORK / FAILED verdict
```

## Open Questions

- How does the system handle test requirements that are ambiguous or impossible to verify in a Docker container (e.g., hardware-specific tests)?
- What happens when epic re-testing detects a regression mid-build -- does it pause coding or create a new task?
- How are the 250-800 test requirements distributed across categories in practice (what's the typical ratio of functional vs style vs accessibility tests)?
- The `coding_prompt_local.md` (469 lines) was not deeply analyzed -- how does it differ from the Docker coding prompt in test verification approach?
