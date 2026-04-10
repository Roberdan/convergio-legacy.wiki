# Mesh Networking

Convergio's mesh layer (`convergio-mesh`) connects multiple daemon nodes into a coordinated cluster. It handles peer discovery, data synchronization, delegation tracking, and multi-transport address resolution.

## Production Topology

The reference deployment uses a 3-node mesh:

| Node | Role | Hardware | Primary Use |
|------|------|----------|-------------|
| M5Max | orchestrator | Apple M5 Max | Central coordination, plan management |
| M1Pro | kernel | Apple M1 Pro | MLX local inference, Telegram/Jarvis |
| omarchy | worker | x86_64 Linux | Task execution, CI runner |

## Peer Discovery

Peers are configured via a `peers.conf` INI file. Each peer entry includes:

- `ssh_alias` — SSH connection alias
- `tailscale_ip` — Tailscale VPN address
- `dns_name` — mDNS/DNS hostname
- `role` — orchestrator, kernel, worker
- `capabilities` — list of supported features
- `thunderbolt_ip` — optional direct link address
- `lan_ip` — optional LAN address
- `status` — active, maintenance, offline

## Multi-Transport Address Resolution

The mesh resolves the best reachable address for each peer with priority:

1. **Thunderbolt** (10.0.0.x) — lowest latency, direct cable
2. **LAN** — local network
3. **Tailscale** (100.x.x.x) — VPN overlay, works everywhere

Each candidate is tested with a 2-second TCP connect timeout. The first reachable address wins.

```
resolve_best_addr("m1pro", fields) → "10.0.0.2:8420" (thunderbolt)
                                    → "192.168.1.50:8420" (lan fallback)
                                    → "100.64.0.3:8420" (tailscale fallback)
```

## Sync Protocol

The mesh uses **Last-Write-Wins (LWW) timestamp-based replication** with delta sync:

### Export/Import Flow

1. Each node exports changes since the last sync timestamp
2. Changes are sent to the peer's `/api/sync/import` endpoint
3. Remote changes are fetched from `/api/sync/export?table={name}&since={timestamp}`
4. Changes are applied locally with LWW conflict resolution
5. Sync metadata is updated per peer/table pair

### Schema Version Guard

Before syncing, the mesh checks schema compatibility:
- Local schema versions are compared against the peer's `/api/health` response
- If any module's schema version differs, sync is rejected to prevent data corruption

### Sync Interval

Configurable via:
1. Explicit parameter
2. `CONVERGIO_SYNC_INTERVAL_SECS` environment variable
3. Default: 30 seconds

### Sync Statistics

Each sync round records metrics in `mesh_sync_stats`:
- `total_sent`, `total_received`, `total_applied`
- `last_sync_at`, `last_latency_ms`
- `last_error` (cleared on success)

## Authentication

### Bearer Token

All mesh requests include an `Authorization: Bearer {token}` header, read from `CONVERGIO_AUTH_TOKEN`.

### HMAC Integrity

An optional HMAC signature layer provides request integrity:
- Signing: `{timestamp}:{method}:{path}:{body_hash}`
- Headers: `X-Mesh-Timestamp`, `X-Mesh-Signature`, `X-Mesh-Body-Hash`
- Shared secret loaded from the peers.conf file

## Delegation Tracking

When work is delegated across nodes, the mesh tracks progress:

| Field | Description |
|-------|-------------|
| `delegation_id` | Unique identifier |
| `status` | running, blocked, done |
| `current_task` | Current pipeline step |
| `output_summary` | Result summary |

The delegation progress table uses UPSERT, maintaining exactly one row per delegation.

## Capability Registry

Nodes advertise their capabilities through the mesh. The capability system supports:
- Registration and discovery of per-node features
- Role-based configuration via `/api/mesh/role-config`
- Convergence tracking across the cluster

## Post-Merge Auto-Sync

The `scripts/hooks/post-merge.sh` hook automatically keeps all mesh nodes aligned after every `git pull` on main. The hook runs in the post-merge git phase and performs:

1. **Local rebuild** — `cargo build --release` for daemon and MCP server
2. **Local restart** — kills running daemon, starts new binary, verifies health
3. **Local heartbeat** — sends heartbeat so the mesh picks up the new version
4. **Parallel peer sync** — for each peer in the registry:
   - SSH pull + build + daemon restart + health check
   - Uses `BatchMode=yes` — skips unreachable peers without blocking

### Peer Registry

Peers are configured as an array in the hook script:

```bash
MESH_PEERS=(
    "roberdandev@Roberdans-MacBook-Pro-M1.local:/Users/roberdandev/GitHub/convergio"
    "roberdan@omarchy:~/GitHub/convergio"
)
```

To add a new node, append an entry in `"user@host:repo_path"` format and ensure SSH key auth is set up (`ssh-copy-id`).

### Install

```bash
ln -sf ../../scripts/hooks/post-merge.sh .git/hooks/post-merge
```

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/mesh/peers` | List all known peers |
| GET | `/api/sync/export` | Export changes for sync |
| POST | `/api/sync/import` | Import changes from peer |
| GET | `/api/mesh/role-config` | Get role configuration |
| GET | `/api/mesh/capabilities` | List node capabilities |
