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

## Mesh Scenarios

### Single Node (default)
```toml
role = "all"
```
All 25+ extensions loaded. No mesh required.

### Two-Node Setup
```
M5 Max (orchestrator) ──mesh──> M1 Pro (kernel)
```
- M5 Max: `role = "orchestrator"` — plans, agents, billing, cockpit
- M1 Pro: `role = "kernel"` — Jarvis, Telegram, MLX inference

### Three-Node Setup
```
Orchestrator ──mesh──> Kernel + Worker
```
- Orchestrator: plans, delegation, monitoring
- Kernel: local AI, Telegram, voice
- Worker: executes delegated tasks, agent runtime
