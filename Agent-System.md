# Agent System

Convergio's agent runtime (`convergio-agent-runtime`) manages the full lifecycle of AI agent processes: spawning, monitoring, heartbeat tracking, reaping, and auto-respawning.

## Agent Lifecycle

```
spawning → running → stopped / failed → reaped
                   ↘ (checkpoint) → respawned (new agent)
```

**Stages:**
- **spawning** — agent record created, worktree being prepared, process about to launch
- **running** — process is alive and sending heartbeats
- **stopped** — process exited normally (committed work)
- **failed** — process exited without committing
- **reaped** — cleaned up by the reaper (stale heartbeat or zombie)

## Spawn Backends

The spawner supports two backends:

### ClaudeCli

For complex tasks requiring file operations and reasoning. Launches `claude` CLI with:
- `--dangerously-skip-permissions` for autonomous operation
- `--model` set by tier (t1=opus, t2=sonnet, t3=haiku)
- `--max-turns 50` to prevent hanging
- Instructions written to `TASK.md` in the worktree

```rust
// Tier-to-model mapping
"t1" → claude-opus-4-6
"t2" → claude-sonnet-4-6
"t3" → claude-haiku-4-5
```

### Script

For deterministic or scripted tasks. Runs an arbitrary command with arguments.

```rust
SpawnBackend::Script { command: "cargo".into(), args: vec!["test".into()] }
```

## Worktree Isolation

Every agent gets its own git worktree, ensuring complete isolation:

1. `git worktree add -b agent/{name} .worktrees/{name} HEAD`
2. Instructions written to `TASK.md` inside the worktree
3. A baseline test script (`init.sh`) is generated
4. Agent stdout/stderr redirected to `agent.log` / `agent.err`
5. On completion: worktree cleaned up with `git worktree remove --force`

**Safety:** Worktree names are validated against path traversal (`..`, `/`, `\`).

## Spawn API

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/agents/spawn` | Spawn a new agent |

**Fields:** `agent_name`, `org_id`, `instructions`, `tier` (t1/t2/t3), `budget_usd`, `task_id` (optional)

## Spawn Monitor

When an agent process exits, the monitor:

1. Reads exit code and log files
2. Checks if the agent made commits (`git log origin/main..HEAD`)
3. If committed: pushes branch and creates a PR via `gh pr create`
4. Updates agent stage in DB (`stopped` or `failed`)
5. Updates the associated plan task status
6. Attempts auto-respawn if a checkpoint exists

A **sentinel watcher** runs in parallel, checking for a `STOP` signal file every 10 seconds and killing the agent process if found.

## Heartbeat Monitoring

Agents register with an expected heartbeat interval. The system tracks liveness:

- **Register:** `INSERT INTO art_heartbeats` with agent_id and interval
- **Beat:** update `last_seen` timestamp
- **Stale detection:** agent is stale when `elapsed > interval * 3`
- **Unregister:** remove on clean shutdown

## Reaper

The reaper runs as a background tokio task on a configurable interval. Each cycle:

1. **Stale heartbeats** — agents with `elapsed > 3x interval` are marked as `reaped`
2. **Zombie spawning** — agents stuck in `spawning` for over 1 hour are reaped
3. **Expired delegations** — auto-returned to the originating node
4. **Orphan scopes** — scope rules for reaped/stopped agents are deleted

## Auto-Respawn

When an agent exits with a saved checkpoint and remaining budget:

1. Check respawn limit (`respawn_count < max_respawns`)
2. Check remaining budget (`budget - spent > 0`)
3. Check for checkpoint data in `art_context` or `lr_checkpoints`
4. Create a continuation agent (`{name}-v{N}`) with:
   - Inherited org_id, task_id, model
   - Remaining budget
   - Parent agent link
5. Write continuation instructions with checkpoint data
6. Spawn in a new worktree with the same backend

The continuation agent reads the checkpoint and resumes work from where the previous agent stopped.

## Resource Management

### Scope Rules

Each agent has scope rules defining which resources it can access:
- `art_scope_rules` table: `agent_id`, `resource` (path), `access` (read/write)
- Cleaned up automatically when agent is reaped or stopped

### Delegation

Agents can be delegated to remote nodes with:
- Expiration tracking
- Auto-return on timeout
- Progress tracking via `delegation_progress` table

### Adaptation

Agents can receive runtime adaptation signals:
- Sentinel files for STOP signals
- Context updates via the context API
- Scheduler integration for queued work
