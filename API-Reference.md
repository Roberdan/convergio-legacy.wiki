# API Reference

Base URL: `http://localhost:8420`

Port: **8420** (default)

Auth: `Authorization: Bearer <token>` (dev-mode bypasses on localhost)

## Core

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/health` | Health check |
| GET | `/api/status` | Platform status |

## Plan System

| Method | Path | Description |
|--------|------|-------------|
| POST | `/api/plan-db/create` | Create a new plan |
| GET | `/api/plan-db/list` | List all plans |
| GET | `/api/plan-db/show/:id` | Show plan details |
| POST | `/api/plan-db/start/:id` | Start plan execution |
| POST | `/api/plan-db/review` | Review a plan (approve/reject) |
| POST | `/api/plan-db/validate` | Validate plan (Thor gate) |
| GET | `/api/plan-db/execution-tree/:plan_id` | Full execution tree |
| POST | `/api/plan-db/task/update` | Update task status/notes |
| POST | `/api/plan-db/task/evidence` | Record task evidence |

### Wave Management

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/plan-db/wave/:wave_id/branch` | Get wave branch info |
| POST | `/api/plan-db/wave/:wave_id/strategy` | Set wave commit strategy |

## Agents

| Method | Path | Description |
|--------|------|-------------|
| POST | `/api/agents/spawn` | Spawn a new agent |
| GET | `/api/agents/list` | List active agents |
| POST | `/api/agents/stop/:id` | Stop an agent |
| GET | `/api/agents/history` | Agent activity history |

## Skills

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/skills/list` | List available skills |
| GET | `/api/skills/:name/prompt` | Get skill prompt template |

## File Locks

| Method | Path | Description |
|--------|------|-------------|
| POST | `/api/locks/acquire` | Acquire a file lock |
| GET | `/api/locks/active` | List active locks |
| POST | `/api/locks/release` | Release a file lock |

## PR Merge Dependencies

| Method | Path | Description |
|--------|------|-------------|
| POST | `/api/merge/dependencies` | Register PR merge dependencies |
| GET | `/api/merge/dependency-queue` | View dependency queue |

## Night Agents

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/night-agents/list` | List night agents |
| POST | `/api/night-agents/:id/drift` | Trigger drift detection for agent |

## Observatory

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/observatory/project/:id/summary` | Project telemetry summary |

## Organization

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/org/list` | List organizations |
| POST | `/api/org/create` | Create organization |
| GET | `/api/org/:id/show` | Organization details |
| POST | `/api/org/:id/dispatch` | Dispatch role to node |

## Workspace

| Method | Path | Description |
|--------|------|-------------|
| POST | `/api/workspace/reap` | Clean orphan worktrees and agents |

## Kernel / Jarvis

| Method | Path | Description |
|--------|------|-------------|
| POST | `/api/kernel/jarvis/config` | Update Jarvis configuration |
| GET | `/api/kernel/jarvis/mcp` | MCP server endpoint (SSE transport) |
| POST | `/api/kernel/chat` | Chat with Jarvis |

## Deploy

| Method | Path | Description |
|--------|------|-------------|
| POST | `/api/deploy/upgrade` | Trigger upgrade |
| GET | `/api/deploy/status` | Current version and upgrade status |
| GET | `/api/deploy/history` | Upgrade history |
| POST | `/api/deploy/diagnostics` | Run self-diagnostics |
| POST | `/api/deploy/diagnostics/report-issue` | Auto-report issues to GitHub |

## Mesh

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/mesh/status` | Mesh network status |
| POST | `/api/mesh/join` | Join a mesh network |
| POST | `/api/mesh/delegate` | Delegate work to peer |
