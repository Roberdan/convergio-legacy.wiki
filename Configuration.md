# Configuration

Convergio uses a TOML configuration file at `~/.convergio/config.toml`. Generate a default config with `cvg setup`.

## Quick Start

```bash
mkdir -p ~/.convergio
cp config.example.toml ~/.convergio/config.toml
# Edit to match your setup
```

## Reference

### `[node]` -- Node Identity

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `name` | string | hostname | Unique name for this node in the mesh |
| `role` | string | `"orchestrator"` | Node role: `"orchestrator"`, `"kernel"`, or `"worker"` |

**Roles:**
- **orchestrator** — central coordination, plan management, agent spawning
- **kernel** — MLX local inference, Telegram/Jarvis integration
- **worker** — task execution, CI runner

```toml
[node]
name = "m5max.local"
role = "orchestrator"
```

### `[daemon]` -- Daemon Settings

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `port` | integer | `8420` | HTTP API listen port |
| `bind` | string | `"0.0.0.0"` | Bind address. Use `"127.0.0.1"` for local-only access |
| `auto_update` | boolean | `true` | Auto-update daemon binary on restart |
| `db_url` | string | (SQLite) | Database connection string (Postgres optional) |

```toml
[daemon]
port = 8420
bind = "0.0.0.0"
auto_update = true
```

### `[mesh]` -- Mesh Networking

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `transport` | string | `"tailscale"` | Transport layer: `"tailscale"` or `"tcp"` |
| `discovery` | string | `"tailscale"` | Peer discovery: `"tailscale"`, `"static"`, or `"mdns"` |

```toml
[mesh]
transport = "tailscale"
discovery = "tailscale"
```

### `[mesh.tailscale]` -- Tailscale Integration

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `enabled` | boolean | `true` | Enable Tailscale transport |

```toml
[mesh.tailscale]
enabled = true
```

### `[[mesh.peers]]` -- Static Peers

Used when `discovery = "static"`. Define each peer as an array entry.

| Field | Type | Description |
|-------|------|-------------|
| `address` | string | Peer address in `host:port` format |
| `name` | string | Human-readable peer name |

```toml
[[mesh.peers]]
address = "192.168.1.10:8420"
name = "worker-node"

[[mesh.peers]]
address = "100.64.0.5:8420"
name = "kernel-node"
```

### `[inference]` -- Cloud LLM

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `default_model` | string | `"claude-sonnet-4-6"` | Default model for cloud inference |
| `api_key_env` | string | `"YOUR_API_KEY_ENV_VAR"` | Name of the env var holding your API key (NOT the key itself) |

```toml
[inference]
default_model = "claude-sonnet-4-6"
api_key_env = "ANTHROPIC_API_KEY"
```

### `[kernel]` -- Local MLX Inference

Only applies to nodes with `role = "kernel"`.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `model` | string | `"mlx-community/Qwen2.5-Coder-7B-Instruct-4bit"` | HuggingFace model ID for local MLX inference |
| `max_tokens` | integer | `2048` | Max tokens per inference call |

```toml
[kernel]
model = "mlx-community/Qwen2.5-Coder-7B-Instruct-4bit"
max_tokens = 2048
```

### `[telegram]` -- Telegram Notifications

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `enabled` | boolean | `false` | Enable Telegram integration |
| `bot_token` | string | — | Bot token from @BotFather |
| `chat_id` | string | — | Target chat or group ID |

```toml
[telegram]
enabled = true
bot_token = "123456:ABC-DEF..."
chat_id = "987654321"
```

## Environment Variables

These environment variables override or supplement config.toml:

| Variable | Description |
|----------|-------------|
| `CONVERGIO_AUTH_TOKEN` | Bearer token for API authentication |
| `CONVERGIO_SYNC_INTERVAL_SECS` | Mesh sync interval (default: 30) |
| `CONVERGIO_LOCAL_TAILSCALE_IP` | Override Tailscale IP detection |
| `CONVERGIO_PYTHON` | Path to Python binary for MLX |
| `CONVERGIO_CLAUDE_BIN` | Path to Claude CLI binary |
| `CONVERGIO_DAEMON_URL` | Daemon URL for agent communication |
| `CONVERGIO_AGENT_ID` | Agent identifier (set by spawner) |
| `CONVERGIO_AGENT_NAME` | Agent name (set by spawner) |
| `CONVERGIO_ORG` | Organization ID (set by spawner) |
| `CONVERGIO_TASK_ID` | Task ID (set by spawner) |
| `CONVERGIO_MLX_TURBOQUANT` | Enable KV cache quantization (use with caution) |

## File Locations

| Path | Description |
|------|-------------|
| `~/.convergio/config.toml` | Main configuration file |
| `~/.convergio/convergio.db` | SQLite database (WAL mode) |
| `~/.convergio/mlx-env/` | Python venv for MLX inference |
| `~/.convergio/peers.conf` | Mesh peer configuration |
