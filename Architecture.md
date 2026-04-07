# Architecture

Convergio v2.0.0 — 36 Rust crates, 29 extensions, 233 API routes, 7+ background loops.

## System Overview

```mermaid
graph TB
    subgraph Clients
        CC[Claude Code]
        CP[GitHub Copilot]
        TG[Telegram / Jarvis]
        CLI[cvg CLI]
        FE[Frontend Dashboard]
    end

    subgraph Daemon["Convergio Daemon :8420"]
        SRV[convergio-server<br/>Axum Router + Auth Middleware]
        
        subgraph Infrastructure
            DB[convergio-db<br/>SQLite WAL + Pool]
            IPC[convergio-ipc<br/>Message Bus + SSE]
            MESH[convergio-mesh<br/>Peer Discovery + Sync]
            SEC[convergio-security<br/>Auth + HMAC + Audit]
            TEL[convergio-telemetry<br/>Tracing + Metrics]
            TYPES[convergio-types<br/>Extension Trait]
        end

        subgraph Platform
            ORCH[convergio-orchestrator<br/>Plans + Tasks + Waves + Gates]
            ART[convergio-agent-runtime<br/>Spawn + Monitor + Reaper]
            INF[convergio-inference<br/>Model Routing]
            AGT[convergio-agents<br/>Catalog: 70 agents]
            PRMT[convergio-prompts<br/>87 Templates]
            EVID[convergio-evidence<br/>Evidence Workflows]
            DEL[convergio-delegation<br/>Peer Delegation]
        end

        subgraph Extensions
            KERN[convergio-kernel<br/>Jarvis + MCP Bridge]
            ORG[convergio-org<br/>Org Design + Dispatch]
            NIGHT[convergio-night-agents<br/>Background Agents + Drift]
            BILL[convergio-billing<br/>Metering + Invoices]
            OBS[convergio-observatory<br/>Timeline + Anomalies]
            BKUP[convergio-backup<br/>Snapshots + Restore]
            SCHED[convergio-scheduler<br/>Policy Decisions]
            DOC[convergio-doctor<br/>11 Health Checks]
            WS[convergio-workspace<br/>Worktree Reaper]
        end
    end

    CC -->|HTTP API| SRV
    CP -->|MCP Protocol| SRV
    TG -->|Webhook| KERN
    CLI -->|HTTP API| SRV
    FE -->|REST + SSE| SRV
    
    SRV --> Infrastructure
    SRV --> Platform
    SRV --> Extensions
```

## Plan Execution Flow

```mermaid
sequenceDiagram
    participant User
    participant API as Daemon API
    participant Exec as Plan Executor<br/>(30s loop)
    participant Spawn as Agent Runtime
    participant Agent as Claude CLI Agent
    participant Gates as Gate Chain
    participant Thor as Validator<br/>(30s loop)

    User->>API: POST /api/plan-db/create
    User->>API: POST /api/plan-db/review
    User->>API: POST /api/plan-db/start/:id
    
    Note over Exec: Picks up pending tasks
    Exec->>API: Find pending tasks in active waves
    Exec->>Spawn: spawn_real_agent(task)
    Spawn->>Spawn: Create worktree + branch
    Spawn->>Spawn: Write TASK.md instructions
    Spawn->>Agent: Launch claude --dangerously-skip-permissions
    
    Agent->>Agent: Read TASK.md, implement
    Agent->>API: POST /api/plan-db/task/complete-flow
    
    API->>Gates: EvidenceGate (has evidence?)
    Gates->>Gates: TestGate (has test_pass?)
    Gates->>Gates: PrCommitGate (has PR URL?)
    Gates->>Gates: WaveBranchGate (correct branch?)
    Gates-->>API: All gates pass
    
    API->>API: Status → submitted
    
    Note over Thor: Processes validation queue
    Thor->>Thor: Verify task evidence
    Thor->>API: Status → done
    
    Note over Exec: Checks wave completion
    Exec->>API: All tasks done → wave_done
    Exec->>API: Start next wave
```

## Gate Chain

```mermaid
graph LR
    E[EvidenceGate<br/>≥1 evidence record] --> T[TestGate<br/>test_pass evidence]
    T --> P[PrCommitGate<br/>PR URL or commit hash<br/>Skipped for DirectToMain]
    P --> W[WaveBranchGate<br/>Correct wave branch<br/>Skipped for DirectToMain]
    W --> WS[WaveSequenceGate<br/>Predecessor wave done]
    WS --> V[ValidatorGate<br/>Thor validation verdict]
    
    style E fill:#4CAF50,color:white
    style T fill:#4CAF50,color:white
    style P fill:#FF9800,color:white
    style W fill:#FF9800,color:white
    style WS fill:#2196F3,color:white
    style V fill:#9C27B0,color:white
```

## 3-Node Mesh

```mermaid
graph LR
    subgraph M5Max["M5Max (orchestrator)"]
        O_ORCH[Orchestrator]
        O_EXEC[Plan Executor]
        O_SEQ[Plan Sequencer]
        O_HEALTH[Agent Health]
        O_API[API :8420]
    end
    
    subgraph M1Pro["M1Pro via tlm1 (kernel)"]
        K_KERN[Kernel / Jarvis]
        K_MLX[MLX Inference]
        K_TG[Telegram Bot]
        K_API[API :8420]
    end
    
    subgraph Omarchy["omarchy (worker)"]
        W_AGENT[Agent Runtime]
        W_SPAWN[Spawner]
        W_API[API :8420]
    end
    
    M5Max <-->|Mesh Sync| M1Pro
    M1Pro <-->|Mesh Sync| Omarchy
    M5Max <-->|Mesh Sync| Omarchy
```

## Extension Trait

```mermaid
classDiagram
    class Extension {
        <<trait>>
        +manifest() Manifest
        +migrations() Vec~Migration~
        +routes(ctx) Option~Router~
        +on_start(ctx) ExtResult
        +health() Health
        +metrics() Vec~Metric~
        +scheduled_tasks() Vec~ScheduledTask~
    }
    
    class OrchestratorExtension {
        +pool: ConnPool
        +notify: Arc~Notify~
        Background: reactor, validator, reaper
        Background: plan_executor, agent_health
        Background: plan_sequencer, file_locks
    }
    
    class AgentRuntimeExtension {
        +pool: ConnPool
        Background: agent_reaper
        Background: worktree_reaper
    }
    
    class KernelExtension {
        +pool: ConnPool
        Jarvis: watchdog + MCP bridge
        Proactive: morning summary, alerts
    }
    
    Extension <|.. OrchestratorExtension
    Extension <|.. AgentRuntimeExtension
    Extension <|.. KernelExtension
    Extension <|.. 26 other extensions
```

## Background Loops

```mermaid
gantt
    title Background Loops (always running)
    dateFormat X
    axisFormat %s
    
    section Orchestrator
    Ali Reactor (IPC events)      :active, 0, 1
    Validator Loop (30s)          :active, 0, 1
    Task Reaper (5min)            :active, 0, 1
    Plan Executor (30s)           :active, 0, 1
    Agent Health Monitor (60s)    :active, 0, 1
    Plan Sequencer (30s)          :active, 0, 1
    File Lock Expiry (60s)        :active, 0, 1
    
    section Agent Runtime
    Agent Reaper (60s)            :active, 0, 1
    Worktree Reaper (6h)          :active, 0, 1
    
    section Other
    Mesh Sync (30s)               :active, 0, 1
    IPC Process Scanner           :active, 0, 1
    Observatory Timeline          :active, 0, 1
    Evidence Workflow Monitor     :active, 0, 1
    HTTP Bridge Poller            :active, 0, 1
```

## Data Model

```mermaid
erDiagram
    PLANS ||--o{ WAVES : contains
    WAVES ||--o{ TASKS : contains
    TASKS ||--o{ TASK_EVIDENCE : has
    TASKS ||--o{ VALIDATION_QUEUE : validates
    VALIDATION_QUEUE ||--o{ VALIDATION_VERDICTS : produces
    PLANS ||--o{ PLANS : "depends_on"
    
    PLANS {
        int id PK
        text name
        text status
        int tasks_done
        int tasks_total
        text depends_on
        text execution_host
    }
    
    WAVES {
        int id PK
        text wave_id
        int plan_id FK
        text status
        text branch_name
        text commit_strategy
    }
    
    TASKS {
        int id PK
        text task_id
        int plan_id FK
        int wave_id FK
        text status
        text executor_agent
        text notes
    }
    
    ART_AGENTS ||--o{ ART_HEARTBEATS : monitors
    ART_AGENTS {
        text id PK
        text agent_name
        text stage
        text workspace_path
        text model
        real budget_usd
        real spent_usd
    }
```

## Commit Strategy (Wave Branch Management)

```mermaid
flowchart TD
    START[Wave starts] --> ASSIGN[Assign branch name<br/>wave/PLAN_ID-WAVE_ID]
    ASSIGN --> DETECT[Determine commit strategy]
    DETECT --> CHECK{All tasks are<br/>test/doc/config?}
    CHECK -->|Yes| DIRECT[DirectToMain<br/>Skip PrCommitGate]
    CHECK -->|No| PR[ViaPr<br/>Require PR + CI]
    DIRECT --> COMMIT[Commit to main branch]
    PR --> BRANCH[Work on wave branch]
    BRANCH --> PRGATE[PrCommitGate + WaveBranchGate]
    PRGATE --> MERGE[Merge PR]
```

---

*All diagrams reflect actual Convergio v2.0.0 code. 36 crates, 29 extensions, 233 routes, 135 DB tables, 70 seeded agents, 87 prompt templates.*
