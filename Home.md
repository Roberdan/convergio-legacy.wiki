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
EXTENSIONS (pluggable)          business lives here
  kernel, org, voice, billing, backup, observatory, deploy, ...

PLATFORM (orchestration)        coordination
  orchestrator, agents, inference, prompts, agent-runtime

INFRASTRUCTURE (core)           must be perfect
  types, telemetry, db, security, ipc, mesh, server, cli
```

## Table of Contents

- [Getting Started](Getting-Started) — Installation, setup, first run
- [Architecture](Architecture) — Crate structure, Extension trait, layered design
- [Node Roles](Node-Roles) — All, Orchestrator, Kernel, Voice, Worker
- [CLI Reference](CLI-Reference) — Complete `cvg` command reference
- [API Reference](API-Reference) — HTTP endpoints
- [Plans & Tasks](Plans-and-Tasks) — Plan lifecycle, waves, gates, evidence, Thor validation
- [Agent System](Agent-System) — Spawning, monitoring, heartbeats, reaping, auto-respawn
- [Mesh Networking](Mesh-Networking) — Multi-node sync, delegation, multi-transport auth
- [Inference](Inference) — MLX local, cloud API, budget-aware model routing
- [Kernel / Jarvis](Kernel-Jarvis) — Telegram bot, intent classification, MCP bridge, proactive features
- [Security](Security) — Auth, trust levels, secrets, sandboxing, audit chain
- [Observatory](Observatory) — Timeline events, anomaly detection, project telemetry
- [Configuration](Configuration) — config.toml reference, environment variables
- [Deploy & Upgrade](Deploy-and-Upgrade) — Self-upgrade, push-all, CI/CD
- [Platform Support](Platform-Support) — macOS, Linux, Windows specifics
- [ADRs](Architecture-Decision-Records) — 29 design decisions documented
