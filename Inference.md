# Inference

Convergio's inference layer (`convergio-inference`) provides intelligent model routing with budget awareness, multi-tier classification, and local MLX inference support.

## Model Tiers

Requests are classified into tiers based on complexity:

| Tier | Label | Default Model | Use Case |
|------|-------|---------------|----------|
| T1 | Trivial | claude-haiku-4-5 | Simple lookups, formatting, classification |
| T2 | Standard | claude-sonnet-4-6 | Code generation, analysis, most tasks |
| T3 | Complex | claude-opus-4-6 | Architecture, multi-step reasoning |
| T4 | Critical | claude-opus-4-6 | Security reviews, critical decisions |

## Routing Pipeline

The `ModelRouter` selects the best model through a 5-step pipeline:

1. **Classify** — semantic tier classification based on prompt content
2. **Budget check** — downgrade tier if agent/org is near budget limit
3. **Filter** — remove unhealthy models and those outside the tier range
4. **Sort** — local/MLX models first, then by cost ascending
5. **Constraint** — apply caller's `max_cost` constraint
6. **Fallback chain** — remaining candidates form the fallback order

### Model Endpoints

Each registered model has:
- `name` — identifier
- `provider` — `Local`, `Cloud`, or `Mlx`
- `url` — API endpoint (empty for MLX)
- `cost_per_1k_input` / `cost_per_1k_output` — USD pricing
- `tier_range` — inclusive range of tiers this model serves
- `healthy` — current health status

## MLX Local Inference

On Apple Silicon nodes (kernel role), Convergio runs inference locally via MLX:

- **No Ollama dependency** — calls `python3 -m mlx_lm` directly as a subprocess
- **Chat template** — uses tokenizer's chat template to prevent special token leaks
- **Zero cost** — local inference is free
- **Default model:** `mlx-community/Qwen2.5-Coder-7B-Instruct-4bit`

### Python Resolution

The MLX backend resolves Python with this priority:
1. `CONVERGIO_PYTHON` environment variable
2. `~/.convergio/mlx-env/bin/python3` (dedicated venv)
3. System `python3`

### TurboQuant Warning

KV cache quantization (`kv_bits`) does **not** work on 4-bit quantized models — it produces garbage output. Only use on FP16/BF16 models. Benchmarks: standard = 34 tokens/sec (perfect), kv_bits=4 on 4-bit model = garbage.

## Budget-Aware Routing

The budget system tracks inference costs per agent, org, and plan:

### Cost Tracking

Every inference call records:
- `agent_id`, `org_id`, `plan_id`
- `model`, `tokens_input`, `tokens_output`
- `cost_usd`, `timestamp`

### Budget Configuration

| Field | Default | Description |
|-------|---------|-------------|
| `daily_token_limit` | 10,000,000 | Max tokens per day |
| `daily_cost_limit_usd` | $50.00 | Max spend per day |
| `downgrade_threshold` | 0.80 | Trigger tier downgrade at 80% usage |

### Automatic Downgrade

When an agent or org exceeds the `downgrade_threshold`:
- T4 Critical → T3 Complex
- T3 Complex → T2 Standard
- T2 Standard → T1 Trivial
- T1 Trivial → T1 Trivial (floor)

### Cost Query API

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/inference/costs` | Get cost summary |
| POST | `/api/inference/complete` | Run inference (routes automatically) |

### Cost Summaries

Available at three scopes:
- **Agent** — today's costs for a specific agent
- **Org** — today's costs for an organization
- **Plan** — lifetime costs for a plan (includes models used)

## Inference Request

```json
{
  "prompt": "Classify this error message...",
  "max_tokens": 500,
  "tier_hint": "t2",
  "agent_id": "agent-123",
  "org_id": "my-org",
  "plan_id": 5,
  "constraints": {
    "max_latency_ms": 5000,
    "max_cost": 0.01
  }
}
```

## Inference Response

```json
{
  "content": "The error indicates...",
  "model_used": "claude-sonnet-4-6",
  "latency_ms": 1200,
  "tokens_used": 150,
  "cost": 0.003
}
```
