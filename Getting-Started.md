# Getting Started

## Prerequisites

- **Rust** 1.75+ (for building from source)
- **macOS 12+**, **Linux** (glibc 2.31+), or **Windows 10+**
- Optional: **Tailscale** (for mesh networking between nodes)
- Optional: **Apple Silicon** (M1/M2/M3/M4) for MLX local inference

## Installation

### From GitHub Releases (recommended)

Download the latest binary for your platform from [Releases](https://github.com/Roberdan/convergio/releases):

| Platform | Asset |
|----------|-------|
| macOS (Apple Silicon) | `convergio-v2.0.0-aarch64-apple-darwin.tar.gz` |
| macOS (Intel) | `convergio-v2.0.0-x86_64-apple-darwin.tar.gz` |
| Linux (x86_64) | `convergio-v2.0.0-x86_64-unknown-linux-gnu.tar.gz` |
| Linux (ARM64) | `convergio-v2.0.0-aarch64-unknown-linux-gnu.tar.gz` |
| Windows | `convergio-v2.0.0-x86_64-pc-windows-msvc.zip` |

```bash
# macOS/Linux
tar xzf convergio-*.tar.gz
sudo mv convergio /usr/local/bin/

# Verify
convergio --version
```

### From Source

```bash
git clone https://github.com/Roberdan/convergio
cd convergio/daemon
cargo build --release
# Binary at: target/release/convergio
```

### Desktop App (Tauri)

```bash
cd convergio-app
cargo install tauri-cli
cargo tauri build
```

## First Run: Setup Wizard

```bash
cvg setup
```

The wizard guides you through 8 steps:

1. **Node name** -- auto-detected from hostname
2. **Role** -- all | orchestrator | kernel | voice | worker
3. **Network** -- LAN or Tailscale (offers to install if missing)
4. **Inference** -- MLX local (macOS only), Cloud API, or both
5. **Telegram** -- Bot token for Jarvis watchdog (kernel/all roles)
6. **Config** -- writes `~/.convergio/config.toml` (backs up existing)
7. **Service** -- installs as launchd (macOS) or systemd (Linux)
8. **Mesh join** -- connects to existing mesh (non-standalone roles)

Skip prompts with defaults: `cvg setup --defaults`

## Running the Daemon

```bash
# Direct
convergio

# As a service (macOS)
launchctl load ~/Library/LaunchAgents/com.convergio.daemon.plist

# As a service (Linux)
systemctl --user start convergio

# Check health
curl http://localhost:8420/api/health
cvg status
```

Default port: **8420**

## MCP Setup (Jarvis Model Context Protocol)

Convergio v2.0.0 exposes an MCP server so any MCP-compatible client (Claude Desktop, VS Code, etc.) can interact with the daemon natively.

### Configure MCP in your client

Add the following to your MCP client configuration (e.g. `~/.claude/mcp_servers.json` for Claude Desktop):

```json
{
  "convergio": {
    "url": "http://localhost:8420/api/kernel/jarvis/mcp",
    "transport": "sse"
  }
}
```

### Configure Jarvis MCP in the daemon

```bash
# Set Jarvis config via API
curl -X POST http://localhost:8420/api/kernel/jarvis/config \
  -H "Content-Type: application/json" \
  -d '{"mcp_enabled": true, "telegram_enabled": true}'
```

Or in `~/.convergio/config.toml`:

```toml
[kernel.jarvis]
mcp_enabled = true
telegram_enabled = true
```

## Skill Commands

Skills are reusable prompt templates available to agents. View and use them:

```bash
# List available skills
cvg skill list

# Get a skill prompt (via API)
curl http://localhost:8420/api/skills/solve/prompt
```

## Daemon Background Loops

When the daemon starts, it automatically runs several background loops (depending on node role):

| Loop | Interval | Purpose |
|------|----------|---------|
| Plan Executor | 30s | Finds pending tasks, spawns agents |
| Plan Sequencer | 30s | Auto-starts plans when dependencies met |
| Agent Health | 60s | Detects stuck tasks, reverts for retry |
| Validator | 30s | Processes validation queue |
| Reaper | 5min | Cleans up dead agents and worktrees |

These loops require no configuration -- they start automatically based on the node's role.

## Directory Structure

| Path | Platform | Purpose |
|------|----------|---------|
| `~/.convergio/config.toml` | All | Main config file |
| `~/.convergio/env` | All | Environment variables (API keys) |
| `~/Library/Application Support/Convergio/` | macOS | Data directory |
| `~/.local/share/convergio/` | Linux | Data directory |
| `%APPDATA%/Convergio/` | Windows | Data directory |
| `convergio.db` | Data dir | SQLite database |

## Next Steps

- [CLI Reference](CLI-Reference) -- all available commands
- [Node Roles](Node-Roles) -- configure your node's purpose
- [Cockpit UI](Cockpit-UI) -- open `http://localhost:8420/cockpit`
