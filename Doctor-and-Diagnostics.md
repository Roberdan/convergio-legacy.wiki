# Doctor & Diagnostics

Convergio includes a built-in diagnostic system (`cvg doctor`) inspired by `flutter doctor` and `brew doctor`. It verifies system health, schema integrity, and self-containment.

## Quick Start

```bash
cvg doctor run              # Run all checks
cvg doctor run --json       # JSON output (for CI/UI)
cvg doctor check core       # Run only core checks
cvg doctor version          # Show doctor + daemon version
cvg doctor history          # Past reports
```

## Check Categories

### Core Checks (v1.0)
| Check | What it verifies |
|-------|-----------------|
| `db_connectivity` | Connection pool returns a connection |
| `migrations_applied` | All extension migrations have been applied |
| `extensions_registered` | 20+ distinct modules have migrations |
| `tables_integrity` | 30+ tables exist in the database |
| `schema_columns` | All columns referenced in code exist in actual schema |
| `disk_log_dir` | Log directory exists or can be created |
| `wal_mode` | SQLite journal_mode = WAL |
| `self_contained` | No hardcoded paths or legacy references in source |

## API Endpoints

```
GET /api/doctor            — Full diagnostic report
GET /api/doctor/version    — Doctor + daemon version info
GET /api/doctor/check/:cat — Run checks for a specific category
GET /api/doctor/history    — Past doctor report history
```

## Report Format

```json
{
  "doctor_version": "1.0.0",
  "daemon_version": "1.2.0",
  "timestamp": "2026-04-06T11:30:00Z",
  "checks": [
    { "name": "db_connectivity", "category": "core", "status": "pass", "message": "...", "duration_ms": 1 }
  ],
  "summary": { "total": 8, "passed": 8, "warnings": 0, "failed": 0, "duration_ms": 12 }
}
```

## Stress Test Suite

The companion stress test suite (`cargo test --features stress-tests --test stress`) includes 23 scenarios:

- **S01-S09**: Subsystem lifecycle tests
- **S10**: Concurrent plans stress test
- **S11-S16**: Infrastructure tests
- **S17-S18**: External interface tests (MCP, OpenAPI)
- **S19**: Full day simulation
- **S20**: Chaos parallel test
- **Schema drift**: Verifies all SQL columns referenced in code exist
- **Coherence**: API route coverage, extension manifests, version consistency
- **Self-contained**: No hardcoded paths or legacy references

## ADR

See [ADR-025: Doctor System + Stress Test Suite](../docs/adr/ADR-025-doctor-stress-tests.md)
