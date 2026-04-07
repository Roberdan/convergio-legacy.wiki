# Security

Convergio's security layer (`convergio-security`) provides authentication, authorization, trust management, audit logging, sandboxing, rate limiting, and SSRF protection.

## Authentication

### Bearer Token

All API requests are authenticated via Bearer tokens:
- Token passed in the `Authorization: Bearer {token}` header
- Token source: `CONVERGIO_AUTH_TOKEN` environment variable

### JWT

The JWT module provides role-based agent tokens with these agent roles:

| Role | Access Level |
|------|-------------|
| **Coordinator** | Unrestricted access to all endpoints |
| **Dashboard** | Read-only access to plans, agents, mesh, health, events |
| **Executor** | Task operations, checkpoints, context, builds, tests, delegations |
| **Kernel** | Kernel endpoints, notifications, health, heartbeats, voice, memory |
| **Worker** | Task updates, delegations, health, heartbeats, IPC, tracking |

### RBAC

Route-level access control enforces role restrictions. Each role has a defined set of allowed API path prefixes. The Coordinator role bypasses all restrictions.

## Trust Levels

Remote peers are assigned trust levels that control their capabilities:

| Level | Value | Description |
|-------|-------|-------------|
| **Untrusted** | 0 | No trust, maximum restrictions |
| **Basic** | 1 | Limited operations, no network access |
| **Standard** | 2 | Normal operations, network allowed |
| **Elevated** | 3 | Extended access, fewer restrictions |
| **Owner** | 4 | Full access, no restrictions |

Trust levels are ordered: `Untrusted < Basic < Standard < Elevated < Owner`.

### Trust API

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/security/trust` | Set trust level for a peer |
| GET | `/api/security/trust` | List all trust records |

Each trust record includes: `peer_name`, `trust_level`, `granted_by`, `reason`, `granted_at`, `expires_at`.

## Secrets Management

Environment variables are filtered based on peer trust level:

- Each env var has a `min_trust_level` via `secret_filters` table
- When delegating work to a peer, env vars are filtered: only vars where `peer_trust >= min_trust_level` are passed
- Default minimum trust for unregistered secrets: `Standard`

Example:
```
API_KEY → min_trust: Elevated (only Owner/Elevated peers see it)
LOG_LEVEL → min_trust: Untrusted (everyone sees it)
```

## Sandbox Policies

Remote peer execution is sandboxed based on trust level:

| Trust Level | Network | Disk Write | CPU (s) | Memory (MB) | Commands |
|-------------|---------|------------|---------|-------------|----------|
| Untrusted | No | No | 60 | 512 | None |
| Basic | No | Yes | 300 | 1024 | cargo, npm, git, ls, cat |
| Standard | Yes | Yes | 3600 | 4096 | All |
| Elevated/Owner | Yes | Yes | Unlimited | Unlimited | All |

Custom sandbox overrides can be set per peer via the `sandbox_overrides` table, taking precedence over trust-based defaults.

## Audit Chain

A tamper-evident SHA-256 hash chain records all agent actions:

### How It Works

1. Each entry contains: `agent_id`, `action`, `target`, `timestamp`, `params_hash`
2. Each entry links to the previous via `prev_hash` (genesis uses 64 zeros)
3. The `entry_hash` is computed from: `{id}{agent_id}{action}{target}{timestamp}{params_hash}{prev_hash}`
4. Chain integrity can be verified by checking hash linkage

### Capabilities

- **Record:** log any agent action with parameters
- **Verify:** cryptographic verification of chain integrity
- **Query:** filter by agent_id and/or action type

## Rate Limiting

A token-bucket rate limiter protects the API:

- Per-IP tracking
- Configurable max requests per minute
- Automatic token refill at `max_per_minute / 60` tokens per second
- Returns HTTP 429 when bucket is empty

## SSRF Protection

Outbound HTTP requests are validated against private/reserved IP ranges:

**Blocked ranges:**
- `10.0.0.0/8` (private)
- `172.16.0.0/12` (private)
- `192.168.0.0/16` (private)
- `127.0.0.0/8` (loopback)
- `169.254.0.0/16` (link-local)
- `0.0.0.0` (unspecified)
- IPv6 loopback, link-local (`fe80::/10`), unique local (`fc00::/7`)

## AEAD Encryption

The `aead` module provides authenticated encryption for sensitive data at rest, using standard AEAD constructions with SHA-256 based key derivation.
