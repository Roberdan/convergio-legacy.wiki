# Node Roles

Every Convergio node has a **role** that determines which extensions load at boot. This reduces memory footprint and attack surface on single-purpose nodes.

## Available Roles

| Role | Description | Extensions Loaded |
|------|-------------|-------------------|
| `all` | All extensions (default, single-node) | Everything |
| `orchestrator` | Plans, delegation, billing, observatory | Infrastructure + platform + orchestrator-specific |
| `kernel` | Local AI (Jarvis), Telegram watchdog | Infrastructure + kernel |
| `voice` | Voice I/O only | Infrastructure + voice |
| `worker` | Receives delegated tasks, runs agents | Infrastructure + worker-specific |

## Configuration

In `~/.convergio/config.toml`:

```toml
[node]
name = "my-machine"
role = "all"   # all | orchestrator | kernel | voice | worker
```

## Extension Loading Rules

Each extension declares `required_roles` in its manifest:
- **Empty** = loaded on ALL roles (infrastructure: db, ipc, mesh, security, etc.)
- **Specific roles** = loaded only when the node matches

### Extension-to-Role Mapping

| Category | Extensions | Roles |
|----------|-----------|-------|
| Infrastructure | db, ipc, mesh, security, orchestrator, agents, inference, prompts, depgraph, org, org-package, http-bridge | All roles |
| Kernel | kernel | kernel, all |
| Voice | voice | voice, kernel, all |
| Worker | agent-runtime, longrunning, file-transport, delegation | worker, orchestrator, all |
| Orchestrator | scheduler, billing, evidence, observatory, build, autoresearch, cockpit, provisioning, multitenancy, backup, deploy | orchestrator, all |

## Background Loops per Role

Each role runs specific background loops automatically. These are scheduled tasks registered by extensions at boot.

### Orchestrator

| Loop | Interval | Purpose |
|------|----------|---------|
| Plan Executor | 30s | Finds pending tasks, spawns agents, enforces gates |
| Plan Sequencer | 30s | Auto-starts plans when upstream dependencies are met |
| Validator | 30s | Processes the validation queue (Thor gate) |
| Agent Health | 60s | Detects stuck/crashed agents, reverts tasks for retry |
| Reaper | 5min | Cleans up dead agents and orphan worktrees |
| Observatory Collector | 5min | Gathers metrics from all nodes |

### Kernel

| Loop | Interval | Purpose |
|------|----------|---------|
| Night Agent Runner | 30min | Runs autonomous night agents (dependency audit, security scan) |
| Drift Detection | 1h | Checks for configuration/dependency drift |
| Telegram Poller | 5s | Polls Telegram for Jarvis commands |

### Worker

| Loop | Interval | Purpose |
|------|----------|---------|
| Task Poller | 30s | Checks for delegated tasks from orchestrator |
| Agent Health | 60s | Local agent health monitoring |
| Reaper | 5min | Cleans up completed/dead local agents |

### All (single-node)

Runs all loops from every role. This is the default for development and single-node deployments.

## Mesh Scenarios

### Single Node (default)
```toml
role = "all"
```
All 26+ extensions loaded. No mesh required.

### Two-Node Setup
```
M5 Max (orchestrator) --mesh--> M1 Pro (kernel)
```
- M5 Max: `role = "orchestrator"` -- plans, agents, billing, cockpit
- M1 Pro: `role = "kernel"` -- Jarvis, Telegram, MLX inference

### Three-Node Setup (Production Reference)
```
M5Max (orchestrator) <-> M1Pro (kernel) <-> omarchy (worker)
```
- **M5Max** (orchestrator): plans, delegation, monitoring, cockpit, observatory
- **M1Pro** (kernel): Jarvis, Telegram, MLX local inference, night agents
- **omarchy** (worker): executes delegated tasks, agent runtime, heavy compute
