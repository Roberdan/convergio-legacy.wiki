# Observatory

The observatory module (`convergio-observatory`) provides system-wide event tracking, anomaly detection, project telemetry, and search capabilities.

## Timeline Events

The timeline is a cross-org event chronology that records everything that happens in the system.

### Event Structure

| Field | Description |
|-------|-------------|
| `id` | Auto-incrementing ID |
| `source` | Origin module (e.g., "orchestrator", "agent-runtime", "mesh") |
| `event_type` | Category (e.g., "agent_spawn", "build_error", "plan_complete") |
| `actor` | Who triggered the event |
| `org_id` | Organization scope (optional) |
| `node_id` | Which node generated the event (optional) |
| `summary` | Human-readable description |
| `details_json` | Structured data payload (optional) |
| `created_at` | Timestamp |

### Compound Filtering

Query the timeline with any combination of filters:

| Filter | Description |
|--------|-------------|
| `org_id` | Filter by organization |
| `source` | Filter by event source module |
| `event_type` | Filter by event category |
| `node_id` | Filter by originating node |
| `since` | Events after this timestamp |
| `until` | Events before this timestamp |
| `limit` | Max results (capped at 500) |

### API

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/observatory/timeline` | Query timeline with filters |
| POST | `/api/observatory/timeline` | Record a new event |

## Anomaly Detection

The observatory automatically detects operational anomalies using statistical thresholds.

### Anomaly Kinds

| Kind | Detection Method |
|------|-----------------|
| **CostSpike** | Current hour cost > 3x average of last 24 hours |
| **ThroughputDrop** | Significant decrease in task completion rate |
| **IdleAgent** | Agent with heartbeats but no task completions in N hours |

### Severity Levels

- **Low** — informational, no action needed
- **Medium** — worth investigating
- **High** — requires attention

### Anomaly Lifecycle

1. Detected by background scanning
2. Persisted to `obs_anomalies` table
3. Displayed on dashboard and available via API
4. Optional webhook notification
5. Resolved manually or automatically

### API

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/observatory/anomalies` | List anomalies (filter by kind, include/exclude resolved) |
| POST | `/api/observatory/anomalies/:id/resolve` | Mark anomaly as resolved |

## Project Telemetry

Per-project aggregated metrics from the timeline and anomaly data.

### Summary Fields

| Field | Description |
|-------|-------------|
| `project_id` | Project identifier |
| `event_count` | Total events referencing this project |
| `agent_events` | Agent-related events (spawn, complete, etc.) |
| `error_events` | Error events (build failures, etc.) |
| `anomaly_count` | Unresolved anomalies for this project |
| `latest_event_at` | Timestamp of most recent event |

### API

```
GET /api/observatory/project/:id/summary
```

Returns:
```json
{
  "ok": true,
  "summary": {
    "project_id": "convergio",
    "event_count": 1523,
    "agent_events": 342,
    "error_events": 18,
    "anomaly_count": 2,
    "latest_event_at": "2026-04-06T10:30:00Z"
  }
}
```

## Search

Full-text search across timeline events, enabling quick discovery of specific incidents or patterns.

## Data Export

The export module provides data extraction capabilities for external analysis tools and long-term archival.

## Webhook Notifications

The `routes_webhook` module supports configuring webhook endpoints that receive notifications when anomalies are detected or specific event patterns occur.

## Dashboard Integration

The observatory serves as the data backend for the Convergio dashboard:
- Timeline view with real-time updates via SSE
- Anomaly alerts with severity indicators
- Per-project telemetry summaries
- Cross-node event correlation
