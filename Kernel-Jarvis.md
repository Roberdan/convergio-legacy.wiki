# Kernel / Jarvis

The kernel module (`convergio-kernel`) provides Convergio's Telegram-based AI assistant (Jarvis), intent classification, grounded inference, MCP bridge, and proactive monitoring features.

## Telegram Watchdog

Jarvis polls Telegram for messages and processes them through a classify-dispatch-reply pipeline:

```
Telegram message → classify intent → dispatch handler → reply → log event
```

### Configuration

```rust
WatchdogConfig {
    daemon_url: "http://localhost:8420",
    poll_interval_secs: 3,
    model: "mlx-community/Qwen2.5-Coder-7B-Instruct-4bit",
}
```

Only authorized chat IDs receive responses. Unauthorized messages are logged and ignored.

## Org-as-Knowledge Interface

Any Convergio org can answer questions about itself through the kernel's intent classification and grounded inference pipeline. This feature exposes org knowledge (mission, objectives, agents) without requiring direct access to the org's internal data.

### How it works

```
Question → classify-intent → factual + confidence ≥ 0.7?
                                 ↓ yes                  ↓ no
                         grounded-infer          escalated=true (cloud hint)
                              ↓
                    {answer, agent: "jarvis-mlx"}
```

1. The org's mission, objectives, and active agents are loaded as context.
2. The question is classified via `POST /api/kernel/classify-intent`.
3. If intent is `factual` and confidence ≥ 0.7: answered locally by Jarvis/MLX (fast, free).
4. Otherwise: `escalated=true` is returned — the caller decides whether to escalate to a cloud model.

### Endpoint

```
POST /api/orgs/:id/ask
Authorization: Bearer <token>
Content-Type: application/json

{ "question": "come creo un piano?", "escalate": false }
```

**Response:**

```json
{
  "answer": "Per creare un piano usa `cvg plan create <name>`...",
  "intent": "factual",
  "confidence": 0.92,
  "escalated": false,
  "agent": "jarvis-mlx",
  "latency_ms": 312
}
```

| Field | Type | Description |
|-------|------|-------------|
| `answer` | `string \| null` | Answer text, or null when escalated |
| `intent` | `string` | Classified intent (`factual`, `escalation`) |
| `confidence` | `float` | Confidence score (0.0–1.0) |
| `escalated` | `bool` | True when cloud model is recommended |
| `agent` | `string` | Which agent answered (`jarvis-mlx` or `claude`) |
| `latency_ms` | `int` | Total response time in milliseconds |

Pass `"escalate": true` to force cloud escalation regardless of confidence.

### CLI

```bash
# Ask a question about an org
cvg org ask convergio "come creo un piano?"

# Force escalation to cloud model
cvg org ask convergio "what is the security architecture?" --escalate

# Human-readable output
cvg org ask convergio "status?" --human
```

### Kernel endpoints used internally

| Endpoint | Purpose |
|----------|---------|
| `POST /api/kernel/classify-intent` | Classifies question → `{intent, confidence}` |
| `POST /api/kernel/grounded-infer` | Generates grounded answer from org context |

These endpoints are called by `convergio-org` via HTTP — `convergio-org` does **not** import `convergio-kernel` directly (ADR-031).

## Intent Classification

Jarvis classifies incoming messages into 12 intent categories:

| Intent | Keywords (IT/EN) |
|--------|-----------------|
| `status` | stato, status, come va, salute, health, alive |
| `plan` | piani, plans, plan, tasks, task |
| `cost` | costi, cost, costs, spending, spesa |
| `help` | /help, help, aiuto, comandi |
| `deploy` | deploy, rilascio, release, ship |
| `night-agents` | night-agent, notturno, overnight |
| `mesh` | mesh, nodi, peers, cluster |
| `security` | security, sicurezza, audit, vulnerability |
| `config` | config, configurazione, settings |
| `code` | (MLX inference fallback) |
| `escalate` | (MLX inference fallback) |
| `general` | (MLX inference fallback) |

### Confidence Scoring

- **Keyword match** — confidence: "high", score: 1.0
- **MLX inference** — confidence: "medium", score: 0.6
- **Unrecognized** — falls back to "general", score: 0.3
- **Cloud escalation hint** — when score < 0.5, suggests escalating to a cloud model

Keywords are matched with specific-first priority to avoid false positives (e.g., "mesh status" matches `mesh`, not `status`).

## Grounded Inference

All Jarvis answers are grounded in **real system data** -- never hallucinated:

1. System context is fetched from live daemon APIs:
   - `/api/health/deep` — component health
   - `/api/plan-db/list` — active plans
   - `/api/ipc/agents` — registered agents
   - `/api/mesh/peers` — mesh topology
2. Context is filtered by intent (only relevant data fetched)
3. MCP tools enrich the context additively
4. The LLM prompt includes strict rules: answer ONLY from system data

### Cloud Escalation

Complex topics (architecture, security, planning, design) are flagged for cloud model escalation, with a boolean `needs_cloud_escalation` returned alongside the response.

## Intent Handlers

Each intent maps to a handler that fetches real data:

| Intent | Handler | Data Source |
|--------|---------|-------------|
| `status` | `fetch_status` | health + plans + agents + mesh |
| `plan` | `fetch_plans` | `/api/plan-db/list` |
| `cost` | `fetch_costs` | `/api/inference/costs` |
| `help` | static text | Built-in command reference |
| `general` | `grounded_inference` | Full system context + LLM |
| `code` | `grounded_inference` | Full system context + LLM |
| `escalate` | `grounded_inference` | Full system context + LLM |

## MCP Bridge

The MCP bridge allows Jarvis to use Model Context Protocol tools to enrich responses:

### Available MCP Tools

| Tool | Description |
|------|-------------|
| `cvg_list_plans` | List all plans with optional status filter |
| `cvg_get_plan` | Get full plan details by ID |
| `cvg_list_agents` | List registered agents with status |
| `cvg_mesh_status` | Get peer topology and connections |
| `cvg_node_readiness` | Run node health checks |
| `cvg_cost_summary` | Spending overview: total cost, plans |
| `cvg_kernel_status` | Kernel status: models loaded, uptime |

### Intent-to-Tool Mapping

The bridge selects relevant tools based on intent:
- `status` / `general` → kernel_status, cost_summary, node_readiness
- `plan` / `code` → list_plans, cost_summary
- `mesh` → mesh_status, node_readiness
- `deploy` → node_readiness, list_agents

MCP tool calls are **fail-safe**: network errors return None, and the existing REST-based flow is never broken.

## Proactive Features

Jarvis includes proactive capabilities that run on schedule:

### Morning Summary

Generates a daily briefing combining:
- System health status
- Plan progress
- Agent health
- Overnight events (last 20 kernel events)

### Alert Forwarding

Monitors for critical events and forwards them:
- Filters events with severity `critical` or `warn`
- Extracts severity, message, and source
- Ready for Telegram notification

### Configuration

Proactive features are configurable at runtime:

| Field | Default | Description |
|-------|---------|-------------|
| `morning_summary_enabled` | true | Daily morning summary |
| `alerts_enabled` | true | Critical alert forwarding |
| `proactive_suggestions_enabled` | false | System state suggestions |

**API:**
- `GET /api/kernel/jarvis/config` — read current config
- `POST /api/kernel/jarvis/config` — update config

## Kernel Events

All Telegram interactions are logged to `kernel_events` with:
- Severity level
- Source (`telegram-watchdog`)
- Original message text (truncated to 500 chars)
- Action taken (classified intent)
