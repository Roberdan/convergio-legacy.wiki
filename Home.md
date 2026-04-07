# Convergio - Documentation

**The invisible infrastructure for autonomous AI organizations.**

Convergio is a modular Rust daemon that manages multi-agent AI systems the way an OS manages processes: spawning, scheduling, monitoring, and coordinating -- so you focus on what agents *do*, not how they run.

## v2.0.0 Highlights

- **Autonomous Plan Executor** -- background loops pick up tasks, spawn agents, enforce gates, and validate completion without human intervention
- **Jarvis MCP Integration** -- Model Context Protocol bridge turns the daemon into an MCP server for any compatible client
- **6 Plans Completed** -- Alpha (CLI-API), Beta (test coverage), Gamma (night agents), Zero (plan executor), Delta (skills + config), plus ongoing Epsilon (safety)
- **3-Node Mesh** -- production topology across M5Max (orchestrator), M1Pro (kernel/MLX), omarchy (x86 worker)
- **Night Agents** -- autonomous background agents (dependency auditor, CI optimizer, security scanner) with drift detection
- **Skill Pipeline** -- reusable skill definitions with prompt templates, executed via `cvg skill list` and daemon API

## Quick Start

```bash
# Clone and build
git clone https://github.com/Roberdan/convergio.git
cd convergio/daemon
cargo build --release

# Configure
mkdir -p ~/.convergio
cp config.example.toml ~/.convergio/config.toml

# Run
./target/release/convergio

# Health check
curl http://localhost:8420/api/health

# CLI
cargo install --path crates/convergio-cli
cvg status
```

## Architecture

```
EXTENSIONS (pluggable)              your business logic
  kernel/Jarvis  org  voice  billing  backup  observatory  night-agents  ...
      |           |     |       |       |         |              |
PLATFORM (coordination)         orchestration layer
  orchestrator  agents  inference  prompts  agent-runtime  evidence
      |           |        |         |           |             |
INFRASTRUCTURE (core)           must be perfect and invisible
  types  telemetry  db  security  ipc  mesh  server  cli
```

**26 Rust crates, single workspace.** Every module implements the `Extension` trait -- one interface for routes, migrations, health, metrics, scheduled tasks. No exceptions.

## Table of Contents

- [Getting Started](Getting-Started) -- Installation, setup, first run, MCP setup
- [Node Roles](Node-Roles) -- All, Orchestrator, Kernel, Voice, Worker + background loops
- [CLI Reference](CLI-Reference) -- Complete `cvg` command reference
- [API Reference](API-Reference) -- HTTP endpoints (plans, agents, locks, skills, merge, etc.)
- [Plans & Tasks](Plans-and-Tasks) -- Plan lifecycle, waves, tasks
- [Agent System](Agent-System) -- Spawning, monitoring, agent runtime
- [Mesh Networking](Mesh-Networking) -- Multi-node, delegation, sync
- [Deploy & Upgrade](Deploy-and-Upgrade) -- Self-upgrade, push-all, CI/CD, v2.0.0 upgrade
- [Cockpit UI](Cockpit-UI) -- Web dashboard, panels, SSE events
- [Desktop App](Desktop-App) -- Tauri app, system tray, installation
- [Inference](Inference) -- MLX local, cloud API, model routing
- [Kernel / Jarvis](Kernel-Jarvis) -- Telegram bot, local AI classification, MCP
- [Security](Security) -- Auth, trust levels, secrets, sandboxing
- [Observatory](Observatory) -- Timeline, anomalies, metrics
- [Configuration](Configuration) -- config.toml reference, hot-reload
- [ADRs](Architecture-Decision-Records) -- Design decisions log
- [Platform Support](Platform-Support) -- macOS, Linux, Windows specifics
