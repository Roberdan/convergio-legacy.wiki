# Deploy & Upgrade

Convergio supports self-upgrade from GitHub Releases, fleet-wide push upgrades, and automated update notifications.

## Upgrading to v2.0.0

v2.0.0 is a major release. Key upgrade steps:

1. **Stop the daemon** on all nodes
2. **Backup your database** (`convergio.db` in your data directory)
3. **Upgrade each node** starting with the orchestrator:
   ```bash
   cvg deploy upgrade --version v2.0.0
   ```
4. **Verify health** after each node restarts:
   ```bash
   curl http://localhost:8420/api/health
   cvg status
   ```
5. **Confirm mesh connectivity** -- all 3 nodes should show as connected:
   ```bash
   cvg mesh status
   ```

### Fleet upgrade (all nodes at once)

```bash
cvg deploy push-all --version v2.0.0 \
  --peers "http://m5max:8420,http://m1pro:8420,http://omarchy:8420" \
  --strategy rolling
```

Rolling strategy upgrades nodes one at a time, verifying health between each.

## 3-Node Production Mesh

The reference deployment uses three nodes:

```
M5Max (orchestrator)  <->  M1Pro (kernel/MLX)  <->  omarchy (x86 worker)
       |                         |                        |
  Plans, API, Cockpit       Jarvis, Telegram         Heavy compute
  Agent spawning             MLX inference            Task execution
  Observatory                Night agents             Build jobs
```

| Node | Role | Hardware | Key Services |
|------|------|----------|-------------|
| M5Max | orchestrator | Apple M5 Max | Plan executor, agent spawning, cockpit, observatory, billing |
| M1Pro | kernel | Apple M1 Pro | Jarvis (Telegram), MLX local inference, night agents |
| omarchy | worker | x86_64 Linux | Delegated task execution, heavy compute, CI builds |

## Self-Upgrade

```bash
# Upgrade to latest release
cvg deploy upgrade

# Upgrade to specific version
cvg deploy upgrade --version v2.0.0

# Check current version
cvg deploy status
```

### Upgrade Flow

1. **Download** -- fetches release asset for your platform from GitHub
2. **Verify** -- checks SHA256 checksum against release checksums
3. **Backup** -- copies current binary to `{data_dir}/backups/convergio.{timestamp}.bak`
4. **Replace** -- extracts new binary and overwrites current
5. **Restart** -- restarts daemon via platform service manager
6. **Rollback** -- if replacement fails, automatically restores backup

### HTTP API

```bash
# Trigger upgrade
curl -X POST http://localhost:8420/api/deploy/upgrade \
  -H "Content-Type: application/json" \
  -d '{"version": "v2.0.0"}'

# Status
curl http://localhost:8420/api/deploy/status

# History
curl http://localhost:8420/api/deploy/history
```

## Push-All (Fleet Upgrade)

Upgrade all mesh peers at once:

```bash
# Rolling (one at a time, safer)
cvg deploy push-all --version v2.0.0 \
  --peers "http://node1:8420,http://node2:8420" \
  --strategy rolling

# Parallel (all at once, faster)
cvg deploy push-all --version v2.0.0 \
  --peers "http://node1:8420,http://node2:8420" \
  --strategy parallel
```

## Auto-Update Notifications

The daemon checks for updates **every 6 hours** via a scheduled task. When a new version is found:

- Logs an info message: `"New version available! Run cvg deploy upgrade"`
- Stores notification in DB for cockpit display
- Desktop app shows an update banner
- CLI `cvg deploy status` shows the available version

**Auto-upgrade is OFF by default** -- the daemon only notifies, never auto-upgrades unless explicitly configured.

## GitHub Release CI

On every tagged push (`v*`), the CI builds for 5 platforms:

| Target | Runner |
|--------|--------|
| aarch64-apple-darwin | macos-14 |
| x86_64-apple-darwin | macos-13 |
| x86_64-unknown-linux-gnu | ubuntu-latest |
| aarch64-unknown-linux-gnu | ubuntu-latest (cross-rs) |
| x86_64-pc-windows-msvc | windows-latest |

Each release includes:
- Platform binary (tar.gz or zip)
- SHA256 checksum file

## Self-Diagnostics

Run internal health checks:

```bash
curl -X POST http://localhost:8420/api/deploy/diagnostics
```

Checks: database, health endpoint, extension routes, disk space, config, GitHub API, deploy status.

### Auto-Report Issues

If diagnostics find failures, create a GitHub issue automatically:

```bash
curl -X POST http://localhost:8420/api/deploy/diagnostics/report-issue \
  -H "Content-Type: application/json" \
  -d '{"gh_token": "ghp_..."}'
```

**Security**: diagnostic reports never include sensitive data (tokens, API keys, full paths with usernames).

## Platform Restart Methods

| Platform | Method |
|----------|--------|
| macOS | `launchctl unload/load` (launchd plist) |
| Linux | `systemctl --user restart convergio` (systemd) |
| Windows | `net stop/start Convergio` (Windows service) |
