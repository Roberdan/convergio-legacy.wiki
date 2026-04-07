# CLI Reference

The `cvg` CLI is a pure HTTP client -- it talks to the daemon via REST API. No internal imports.

## Global Options

```bash
cvg --help          # Show all commands
cvg <command> --help # Show command help
```

## Commands

### User Commands

| Command | Description |
|---------|-------------|
| `cvg setup` | Interactive setup wizard (8 steps) |
| `cvg setup --defaults` | Setup with all defaults |
| `cvg status` | Show platform status, plans, activity |
| `cvg chat [message]` | Interactive AI chat |
| `cvg cheatsheet` | Quick-reference command list |
| `cvg api` | Open API documentation |
| `cvg who list` | Show online agents, sessions, peers |

### Plan Management

| Command | Description |
|---------|-------------|
| `cvg plan create` | Create a new execution plan |
| `cvg plan list` | List all plans |
| `cvg plan show <id>` | Show plan details |
| `cvg plan start <id>` | Start plan execution |
| `cvg plan complete <id>` | Mark plan complete |
| `cvg plan cancel <id>` | Cancel a plan |
| `cvg plan validate <id>` | Validate plan before start |
| `cvg plan tree <id>` | Show plan as tree |

### Task Management

| Command | Description |
|---------|-------------|
| `cvg task list` | List tasks |
| `cvg task create` | Create task |
| `cvg task submit <id>` | Submit task for review |
| `cvg task approve <id>` | Approve a task |
| `cvg task complete <id>` | Mark task complete (sets evidence + submits) |

### Agent Operations

| Command | Description |
|---------|-------------|
| `cvg agent list` | List all agents |
| `cvg agent spawn` | Spawn a new agent |
| `cvg agent stop <id>` | Stop an agent |
| `cvg agent history` | Agent activity history |
| `cvg agent catalog` | Show available agent templates |

### Deploy & Upgrade

| Command | Description |
|---------|-------------|
| `cvg deploy upgrade` | Upgrade to latest version |
| `cvg deploy upgrade --version v2.0.0` | Upgrade to specific version |
| `cvg deploy push-all --version v2.0.0 --peers host1,host2` | Upgrade all peers |
| `cvg deploy status` | Current version and last upgrade |
| `cvg deploy history` | Upgrade history |

### Build & CI

| Command | Description |
|---------|-------------|
| `cvg build trigger` | Trigger self-build |
| `cvg build status` | Build status |
| `cvg build deploy` | Deploy latest build |

### Mesh & Delegation

| Command | Description |
|---------|-------------|
| `cvg mesh status` | Mesh network status |
| `cvg mesh join <url>` | Join a mesh |
| `cvg delegation create` | Delegate work to peer |
| `cvg delegation list` | List delegations |

### Kernel & Voice

| Command | Description |
|---------|-------------|
| `cvg kernel status` | Kernel (Jarvis) status |
| `cvg kernel chat <msg>` | Chat with local kernel |
| `cvg voice speak <text>` | Text-to-speech |
| `cvg voice transcribe` | Speech-to-text |

### Organization

| Command | Description |
|---------|-------------|
| `cvg org list` | List organizations |
| `cvg org create` | Create organization |
| `cvg org show <id>` | Organization details |

### Monitoring

| Command | Description |
|---------|-------------|
| `cvg audit` | Audit trail report |
| `cvg review list` | Pending reviews |
| `cvg channel list` | Notification channels |
| `cvg bus watch` | Watch message bus events |

### Utilities

| Command | Description |
|---------|-------------|
| `cvg cleanup` | Clean stale worktrees |
| `cvg reap` | Clean orphan agents |
| `cvg lock list` | List resource locks |
| `cvg checkpoint save` | Save plan checkpoint |
| `cvg skill list` | List available skills |
| `cvg ask <alias> <msg>` | Ask via agent alias |
| `cvg claude <name>` | Register Claude Code session |
| `cvg copilot <name>` | Register Copilot session |
