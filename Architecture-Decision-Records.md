# Architecture Decision Records

This page indexes all Architecture Decision Records (ADRs) for Convergio. ADRs document significant design choices, their context, and rationale. They are stored in `docs/adr/` in the repository.

## Index

| ADR | Title | Summary |
|-----|-------|---------|
| [001](https://github.com/Roberdan/convergio/blob/main/docs/adr/ADR-001-new-repo-over-refactoring.md) | New repository over refactoring | Started fresh instead of refactoring the old ConvergioPlatform monolith |
| [002](https://github.com/Roberdan/convergio/blob/main/docs/adr/ADR-002-extension-trait-single-contract.md) | Extension trait as single contract | All modules implement one `Extension` trait for routes, migrations, health, metrics |
| [003](https://github.com/Roberdan/convergio/blob/main/docs/adr/ADR-003-sqlite-wal-over-postgres.md) | SQLite + WAL over Postgres | Chose SQLite in WAL mode for zero-dependency deployment |
| [004](https://github.com/Roberdan/convergio/blob/main/docs/adr/ADR-004-cli-pure-http-client.md) | CLI as pure HTTP client | The `cvg` CLI is a thin HTTP client with no business logic |
| [005](https://github.com/Roberdan/convergio/blob/main/docs/adr/ADR-005-isolated-worktrees-per-task.md) | Isolated worktrees per task | Each agent task runs in its own git worktree for full isolation |
| [006](https://github.com/Roberdan/convergio/blob/main/docs/adr/ADR-006-no-squash-merge.md) | No squash merge | Preserve full commit history for traceability |
| [007](https://github.com/Roberdan/convergio/blob/main/docs/adr/ADR-007-agents-md-universal.md) | AGENTS.md universal over CLAUDE.md | Use tool-agnostic AGENTS.md instead of Claude-specific config |
| [008](https://github.com/Roberdan/convergio/blob/main/docs/adr/ADR-008-domain-event-sink-via-appcontext.md) | DomainEventSink via AppContext | Domain events emitted through a shared trait object in AppContext |
| [009](https://github.com/Roberdan/convergio/blob/main/docs/adr/ADR-009-agent-spawning-real-processes.md) | Agent spawning with real processes | Agents are real OS processes, not threads or actors |
| [010](https://github.com/Roberdan/convergio/blob/main/docs/adr/ADR-010-thor-pre-post-review.md) | Thor pre+post review | Plans require Thor review before start and after completion |
| [011](https://github.com/Roberdan/convergio/blob/main/docs/adr/ADR-011-merge-commit-only.md) | Merge commit only (enforced) | No squash or rebase merges — merge commits only for clean history |
| [012](https://github.com/Roberdan/convergio/blob/main/docs/adr/ADR-012-launchd-absolute-paths.md) | launchd with absolute paths | launchd services must use absolute paths — minimal PATH available |
| [013](https://github.com/Roberdan/convergio/blob/main/docs/adr/ADR-013-inference-multi-tier-routing.md) | Inference multi-tier routing | 4-tier model routing (t1-t4) with budget-aware downgrade |
| [014](https://github.com/Roberdan/convergio/blob/main/docs/adr/ADR-014-monitor-waitpid.md) | Monitor with waitpid | Use waitpid for reliable process monitoring instead of polling /proc |
| [015](https://github.com/Roberdan/convergio/blob/main/docs/adr/ADR-015-mlx-inference-kernel-jarvis.md) | MLX Direct Inference for Kernel/Jarvis | Direct MLX subprocess calls instead of Ollama for local inference |
| [016](https://github.com/Roberdan/convergio/blob/main/docs/adr/ADR-016-role-based-extension-loading.md) | Role-based Extension Loading | Load only extensions relevant to the node's role |
| [017](https://github.com/Roberdan/convergio/blob/main/docs/adr/ADR-017-deploy-self-upgrade-system.md) | Deploy and Self-Upgrade System | Daemon can self-upgrade binary and push updates across mesh |
| [018](https://github.com/Roberdan/convergio/blob/main/docs/adr/ADR-018-setup-wizard-multiplatform.md) | Setup Wizard -- Multi-Platform with Rollback | Interactive setup wizard supporting macOS, Linux, Windows |
| [019](https://github.com/Roberdan/convergio/blob/main/docs/adr/ADR-019-tauri-desktop-app.md) | Tauri Desktop App with System Tray | Tauri-based desktop app with system tray for local management |
| [020](https://github.com/Roberdan/convergio/blob/main/docs/adr/ADR-020-cli-api-contract-enforcement.md) | CLI-API Contract Enforcement | Automated contract tests ensure CLI commands match API endpoints |
| [021](https://github.com/Roberdan/convergio/blob/main/docs/adr/ADR-021-mlx-inference-setup.md) | MLX Inference + Telegram Setup | Automated setup for MLX Python environment and Telegram bot |
| [022a](https://github.com/Roberdan/convergio/blob/main/docs/adr/ADR-022-e2e-test-harness.md) | E2E Test Harness via tower::oneshot | End-to-end tests using tower's oneshot for in-process HTTP |
| [022b](https://github.com/Roberdan/convergio/blob/main/docs/adr/ADR-022-enforcement-first-gates.md) | Enforcement-First Gates for Plan/Task System | Gates block transitions before they happen, not after |
| [023](https://github.com/Roberdan/convergio/blob/main/docs/adr/ADR-023-mesh-multi-transport-auth.md) | Mesh Multi-Transport Auth | HMAC + Bearer authentication for multi-transport mesh |
| [024](https://github.com/Roberdan/convergio/blob/main/docs/adr/ADR-024-telegram-watchdog-grounded.md) | Telegram Watchdog -- Grounded Responses | Jarvis answers grounded in real system data, never hallucinated |
| [025a](https://github.com/Roberdan/convergio/blob/main/docs/adr/ADR-025-doctor-stress-tests.md) | Doctor System + Stress Test Suite | Built-in doctor command with stress testing capabilities |
| [025b](https://github.com/Roberdan/convergio/blob/main/docs/adr/ADR-025-night-agent-smart-routing.md) | Night Agent Smart Routing -- MLX Local Default | Night agents default to local MLX to minimize cloud costs |
| [025c](https://github.com/Roberdan/convergio/blob/main/docs/adr/ADR-025-plan-restructuring.md) | Plan Restructuring -- From 7 to 4 | Consolidated plan structure: Alpha, Beta, Gamma, Delta, Epsilon |
| [029](https://github.com/Roberdan/convergio/blob/main/docs/adr/ADR-029-multi-agent-safety.md) | Multi-Agent Safety Infrastructure | Safety rails for multi-agent execution: sandboxing, trust, audit |

## How to Add an ADR

1. Create `docs/adr/ADR-NNN-short-title.md`
2. Use the standard template (title, status, context, decision, consequences)
3. Update this wiki page with a link and one-line summary
