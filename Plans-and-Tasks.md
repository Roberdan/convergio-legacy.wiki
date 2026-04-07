# Plans and Tasks

Convergio's orchestration system manages work through a hierarchy of **Plans**, **Waves**, and **Tasks**. The daemon enforces strict lifecycle gates at every transition, ensuring no shortcuts.

## Plan Lifecycle

A plan progresses through these statuses:

```
todo → (Thor pre-review) → in_progress → done
                                       → cancelled
```

**Key rules:**
- A plan cannot start without at least one task (`StartGate`)
- A plan cannot start without a passing Thor pre-review (`ThorPreReview` gate)
- Plans are created with metadata: `objective`, `motivation`, `requester`

### API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/plan-db/list` | List plans (filter by `?status=` or `?project_id=`) |
| POST | `/api/plan-db/create` | Create a plan with project_id, name, objective, motivation, requester |
| GET | `/api/plan-db/json/:plan_id` | Get full plan details |
| POST | `/api/plan-db/start/:plan_id` | Start a plan (requires Thor pre-review + StartGate) |
| POST | `/api/plan-db/complete/:plan_id` | Mark plan as done |
| POST | `/api/plan-db/cancel/:plan_id` | Cancel a plan |

## Waves

Waves are the sequential execution units within a plan. Tasks within a wave run in parallel; waves execute sequentially.

- Each wave gets **one branch** (`wave/{plan_id}-{wave_id}`)
- Commit strategy per wave: `direct_to_main` (tests, docs) or `via_pr` (features, fixes)
- The `WaveSequenceGate` blocks tasks in wave N+1 until all tasks in wave N reach a terminal status (`done`, `submitted`, `cancelled`, `skipped`)

### Wave Branch API

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/plan-db/wave-branch/assign/:wave_id` | Assign branch to wave |
| GET | `/api/plan-db/wave-branch/status/:wave_id` | Get wave branch info |

## Task Lifecycle

Tasks have these statuses:

```
pending → in_progress → submitted → done
                      → blocked
                      → skipped
                      → cancelled
```

### API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/plan-db/task/create` | Create a task (plan_id, wave_id, title required) |
| POST | `/api/plan-db/task/update` | Update task status/notes/output (requires `agent_id` for status changes) |
| POST | `/api/plan-db/task/complete-flow` | One-shot: evidence + test_pass + submit |
| POST | `/api/plan-db/task/delete/:id` | Delete task (only from draft/todo plans) |

### Task Fields

- `task_id` — string identifier (e.g., "T1-01")
- `plan_id` — parent plan
- `wave_id` — parent wave
- `title`, `description` — human-readable
- `status` — lifecycle state
- `notes` — must contain PR URL or commit hash before submission
- `executor_agent` — which agent is working on it
- `tokens` — token usage tracking
- `output_data` — agent output

## Gate Chain

Every task status transition is guarded by gates. The daemon runs the relevant gates **before** applying the change. If any gate fails, the transition is blocked.

### Transition to `in_progress`

| Gate | Check |
|------|-------|
| **WaveSequenceGate** | All tasks in the predecessor wave must be terminal |

### Transition to `submitted`

Gates are checked in this order:

| Gate | Check |
|------|-------|
| **EvidenceGate** | Task must have at least 1 evidence record |
| **TestGate** | Task must have evidence of type `test_pass` |
| **PrCommitGate** | Task notes must contain a PR URL or commit hash (skipped for `direct_to_main` waves) |
| **WaveBranchGate** | Task must be on the correct wave branch (skipped for `direct_to_main` waves) |

### Transition to `done`

| Gate | Check |
|------|-------|
| **ValidatorGate** | Task must have a passing validation verdict (Thor promotes to done) |

### Import operations

| Gate | Check |
|------|-------|
| **ImportGate** | Can only add tasks to plans in `todo`, `draft`, or `approved` status |

## Evidence

Evidence records prove that work was done. Required before a task can be submitted.

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/plan-db/task/evidence` | Record evidence for a task |

**Fields:** `task_db_id`, `evidence_type` (`test_result`, `test_pass`, `manual`), `command`, `output_summary`, `exit_code`

## Validation (Thor)

Only the Thor validator can promote tasks from `submitted` to `done`.

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/plan-db/validate` | Validate a task (Thor gate) |
| POST | `/api/plan-db/review` | Review a plan (pre-review required before start) |

## Autonomous Plan Executor

The daemon runs a background loop (every 30 seconds) that:

1. Finds pending tasks in active waves of in-progress plans
2. Spawns real agents to execute them
3. Monitors agent completion and updates task status

This transforms Convergio from "tracks plans" to "executes plans" autonomously.

## Execution Tree

The execution tree endpoint provides a hierarchical view of a plan's progress:

```
GET /api/plan-db/execution-tree/:plan_id
```

Returns plan with nested waves, each containing their tasks with current status.
