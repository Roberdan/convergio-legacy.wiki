# Convergio — Documentation

Convergio is a modular daemon for autonomous AI organizations. It provides invisible infrastructure — like the internet for AI businesses.

## Quick Start

```bash
# Install
curl -fsSL https://github.com/Roberdan/convergio/releases/latest/download/install.sh | sh

# Or build from source
cd daemon && cargo build --release

# Setup (interactive wizard)
cvg setup

# Check status
cvg status
```

## Architecture

```
EXTENSIONS (pluggable)          ← business lives here
  kernel, org, voice, billing, backup, observatory, deploy, ...

PLATFORM (orchestration)        ← coordination
  orchestrator, agents, inference, prompts, agent-runtime

INFRASTRUCTURE (core)           ← must be perfect
  types, telemetry, db, security, ipc, mesh, server, cli
```

## Table of Contents

- [Getting Started](Getting-Started) — Installation, setup, first run
- [Node Roles](Node-Roles) — All, Orchestrator, Kernel, Voice, Worker
- [CLI Reference](CLI-Reference) — Complete `cvg` command reference
- [API Reference](API-Reference) — HTTP endpoints
- [Plans & Tasks](Plans-and-Tasks) — Plan lifecycle, waves, tasks
- [Agent System](Agent-System) — Spawning, monitoring, agent runtime
- [Mesh Networking](Mesh-Networking) — Multi-node, delegation, sync
- [Deploy & Upgrade](Deploy-and-Upgrade) — Self-upgrade, push-all, CI/CD
- [Cockpit UI](Cockpit-UI) — Web dashboard, panels, SSE events
- [Desktop App](Desktop-App) — Tauri app, system tray, installation
- [Inference](Inference) — MLX local, cloud API, model routing
- [Kernel / Jarvis](Kernel-Jarvis) — Telegram bot, local AI classification
- [Security](Security) — Auth, trust levels, secrets, sandboxing
- [Observatory](Observatory) — Timeline, anomalies, metrics
- [Configuration](Configuration) — config.toml reference, hot-reload
- [ADRs](Architecture-Decision-Records) — Design decisions log
- [Platform Support](Platform-Support) — macOS, Linux, Windows specifics
