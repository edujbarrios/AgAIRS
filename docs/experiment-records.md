# Experiment records

One set of conventions for identifying runs, describing them and storing their metrics, so that tracking, comparison, plotting, resumption and reproducibility all read the same records. Skills that apply it: [experiment-tracking](../curation/skills/experiment-tracking/SKILL.md) (creating records), [experiment-comparison](../curation/skills/experiment-comparison/SKILL.md) (reading them), [checkpoint-and-resume](../curation/skills/checkpoint-and-resume/SKILL.md), [reproducibility](../curation/skills/reproducibility/SKILL.md), [training-curves](../curation/skills/training-curves/SKILL.md).

## Identifiers

| Identifier | Meaning | Convention |
|---|---|---|
| `experiment_id` | one designed comparison or configuration under one hypothesis (e.g. "GroupNorm vs BatchNorm") | `E<number>` or a short slug; stable for the project's lifetime |
| `run_id` | one execution of an experiment configuration with one seed | `<experiment_id>-s<seed>-<short timestamp or counter>`; never reused |
| `parent_run_id` | the run this one resumes or derives from | empty for fresh runs |
| `hypothesis_id` | entry in `HYPOTHESES.md` | `H<number>` |

A resumed run keeps its `run_id` and records a resume event; a re-run from scratch gets a new `run_id`.

## Run metadata (`experiments/<experiment_id>/<run_id>/meta.json` or YAML)

`run_id`, `experiment_id`, `parent_run_id`, `hypothesis_id`, research objective (short), `status` (planned / running / completed / failed / stopped / discarded), dataset name + version + fingerprint, split ID, model configuration (or path) and model revision/hash, hardware profile reference, training profile name + version + status, hyperparameters (including effective batch size), seed(s), software versions (or lockfile reference), code revision + dirty flag, start/end time and training duration, checkpoint locations, artifact hashes where useful, failure description (if any), conclusion and limitations (filled after analysis).

Use the existing [experiment-config example](../templates/declarative/experiment-config.example.yaml) for configuration and [EXPERIMENT_LOG.md](../templates/EXPERIMENT_LOG.md) for the human-readable log. Do not introduce a third format.

## Metric history schema

Long format: one row per (run, phase, metric, step). Works identically as CSV, JSON (array of objects), JSONL or Parquet.

| Field | Required | Description |
|---|---|---|
| `run_id` | yes | run identifier |
| `phase` | yes | `train`, `val` or `test` — never mixed in one series |
| `metric` | yes | key defined in the project's `METRICS_SCHEMA.md` |
| `value` | yes | measured number; never imputed |
| `unit` | recommended | e.g. `nats`, `%`, `samples/s`, `GiB`, empty for unitless |
| `step` | yes | global step at which the value was logged (the x-axis default) |
| `optimizer_step` | when relevant | optimizer updates completed (differs from `step` with accumulation if `step` counts micro-batches; state the convention) |
| `epoch` | optional | fractional epochs allowed |
| `samples_seen` / `tokens_seen` | optional | cumulative training samples or tokens |
| `aggregation` | recommended | how the value was reduced: `last`, `mean_over_interval`, `mean_over_dataset`, `ema_0.9`, … |
| `timestamp` | optional | wall time (ISO 8601) or seconds since run start |

Machine-readable example: [metrics-schema.example.json](../templates/declarative/metrics-schema.example.json). Project template: [METRICS_SCHEMA.md](../templates/METRICS_SCHEMA.md).

Rules: training, validation and test values are separate rows with different `phase`; smoothing is computed at plot time (or stored as a separately named metric with its `aggregation`), never in place of raw values; missing values are absent rows, not zeros.

## How shared utilities consume records

- Plotting utilities take a list of metric-history tables plus a style; they filter by `run_id`, `phase`, `metric`, use `step` (or `samples_seen`/`tokens_seen`) as x, and group runs by `experiment_id` for seed bands.
- Comparison utilities join histories with run metadata to check comparability (dataset fingerprint, split, training profile, budget) before computing tables.
- Resume utilities read `parent_run_id` and the last logged `step` to continue without duplicating rows.

## Evidence preservation

Records are append-only. Never overwrite a completed run's history or metadata; corrections are new entries that reference the original.
