# Metrics schema — v<version>

Declarative example: AgAIRS `templates/declarative/metrics-schema.example.json`.

## Metric history (long format; CSV/JSONL/Parquet)
| Field | Type | Description |
|---|---|---|
| `experiment_id` | string | run identifier |
| `step` | int | global optimizer step (after accumulation) |
| `epoch` | float | epoch (fractional allowed) |
| `split` | enum | train / val / test |
| `metric` | string | key from the metric definitions table |
| `value` | float | measured value (no imputation) |
| `wall_time` | float | seconds since run start |
| `seed` | int | run seed |

## Metric definitions
| Key | Definition | Implementation | Higher is better | Unit |
|---|---|---|---|---|
| `val_macro_f1` | macro-averaged F1 over classes | <library.function version> | yes | — |

## Experiment metadata
See experiment-comparison skill for the field list (`experiments/<id>/meta.json`).

## Rules
- Validation metrics logged at their real steps; never forward-filled.
- Smoothing never stored in place of raw values.
