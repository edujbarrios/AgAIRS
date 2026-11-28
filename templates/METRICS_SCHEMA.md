# Metrics schema — v<version>

Conventions: AgAIRS [docs/experiment-records.md](../docs/experiment-records.md#metric-history-schema). Declarative example: [metrics-schema.example.json](declarative/metrics-schema.example.json).

## Metric history (long format; CSV / JSON / JSONL / Parquet)
| Field | Type | Required | Description |
|---|---|---|---|
| `run_id` | string | yes | run identifier (one seed, one execution) |
| `phase` | enum | yes | `train` / `val` / `test` — never mixed in one series |
| `metric` | string | yes | key from the definitions table below |
| `value` | float | yes | measured value (no imputation) |
| `unit` | string | recommended | e.g. `nats`, `%`, `samples/s`, `GiB` |
| `step` | int | yes | global step at logging time (project convention: <micro-batch or optimizer steps>) |
| `optimizer_step` | int | when relevant | optimizer updates completed |
| `epoch` | float | optional | fractional allowed |
| `samples_seen` | int | optional | cumulative training samples |
| `tokens_seen` | int | optional | cumulative training tokens |
| `aggregation` | string | recommended | `last`, `mean_over_interval`, `mean_over_dataset`, … |
| `timestamp` | string/float | optional | ISO 8601 or seconds since run start |

The experiment, seed and configuration are joined from run metadata via `run_id`; they are not repeated in every row.

## Metric definitions
| Key | Definition | Implementation | Higher is better | Unit |
|---|---|---|---|---|
| `val_macro_f1` | macro-averaged F1 over classes | <library.function version> | yes | — |

## Rules
- Validation metrics logged at their real steps; never forward-filled.
- Smoothing never stored in place of raw values.
- Missing values are absent rows, not zeros.
