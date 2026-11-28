---
name: training-curves
description: Produces training curves from real experiment logs whenever meaningful metrics exist — training and validation loss, accuracy, F1, precision, recall, perplexity and task metrics, learning rate, gradient norm and clipping, throughput, time per epoch, GPU memory and utilization, effective batch size — with correct step/epoch alignment, annotations for best checkpoint, early stopping, LR changes, interruptions, overfitting, instability, divergence and plateaus, and documented smoothing. Use after or during any training run.
license: Apache-2.0
metadata:
  family: scientific-visualization
  version: "0.1.0"
---

# Training curves

## Activation

Any training run with logged metrics. Training curves are required whenever meaningful training metrics are available.

## Inputs

Raw metric histories in machine-readable form (CSV/JSONL/Parquet; or TensorBoard/MLflow exports) following the project's [metrics schema](../../../templates/METRICS_SCHEMA.md): at least `experiment_id, step, epoch, split, metric, value, wall_time`.

## Method

1. **Discover available metrics** from the actual logs; list them. Do not plot metrics that were not logged; do not generate irrelevant graphs.
2. **Group** into panels: losses; task metrics; optimization (LR, gradient norm, clip fraction, GradScaler scale); systems (throughput, step time, memory, utilization).
3. **Align x-axes correctly:**
   - Use `step` (optimizer steps) as the common axis; convert epochs to steps when mixing.
   - Training metrics logged every N steps and validation every epoch are plotted at their **own** x positions — never index-aligned.
   - With gradient accumulation, define step as the optimizer step and state it.
   - For distributed runs, steps are global steps.
   - Optionally plot against tokens/samples seen or wall-clock (state which).
4. **Annotate** when present in logs: best validation checkpoint, early-stopping point, LR schedule changes/restarts, training interruptions/resumes, divergence (NaN), plateaus.
5. **Smoothing:** keep the raw curve visible (light) when smoothing; document method and parameter (e.g. EMA α=0.9, rolling window 50 steps). Never replace raw data.
6. **Multiple seeds:** plot mean with a band (std or CI — state which) and optionally individual runs; align by step.
7. **Interpret** briefly in Markdown: overfitting (train ↓, val ↑), instability (spikes), underfitting, convergence.
8. Save figures with the project naming convention; keep the raw histories next to them.

## Missing data

If a metric is missing for some steps/runs, leave gaps (do not interpolate) and note it. Never fabricate missing values.

## Implementation

Use (or create once) the project's shared `plot_training_curves` / `plot_metric_curves` utilities ([scientific-visualization](../scientific-visualization/SKILL.md)); Lispyn's documented `curve`/`defcurve` macros are an option for projects that use Lispyn ([research-macros](../research-macros/SKILL.md)).

## Failure modes

Plotting validation points at training-step indices; mixing per-epoch averages with per-step values without labels; log scale hiding divergence; omitting the LR curve when diagnosing instability.

## Related skills

scientific-visualization, training-stability-debugging, experiment-comparison.
