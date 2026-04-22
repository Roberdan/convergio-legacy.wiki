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
| macOS (Apple Silicon) | `convergio-v2.124.0-aarch64-apple-darwin.tar.gz` |
| macOS (Intel) | `convergio-v2.124.0-x86_64-apple-darwin.tar.gz` |
| Linux (x86_64) | `convergio-v2.124.0-x86_64-unknown-linux-gnu.tar.gz` |
| Linux (ARM64) | `convergio-v2.124.0-aarch64-unknown-linux-gnu.tar.gz` |
| Windows | `convergio-v2.124.0-x86_64-pc-windows-msvc.zip` |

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

1. **Node name** — auto-detected from hostname
2. **Role** — all | orchestrator | kernel | voice | worker
3. **Network** — LAN or Tailscale (offers to install if missing)
4. **Inference** — MLX local (macOS only), Cloud API, or both
5. **Telegram** — Bot token for Jarvis watchdog (kernel/all roles)
6. **Config** — writes `~/.convergio/config.toml` (backs up existing)
7. **Service** — installs as launchd (macOS) or systemd (Linux)
8. **Mesh join** — connects to existing mesh (non-standalone roles)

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

- [CLI Reference](CLI-Reference) — all available commands
- [Node Roles](Node-Roles) — configure your node's purpose
- [Cockpit UI](Cockpit-UI) — open `http://localhost:8420/cockpit`
