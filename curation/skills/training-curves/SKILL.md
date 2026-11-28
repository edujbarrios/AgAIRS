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

Raw metric histories in machine-readable form (CSV/JSON/JSONL/Parquet; or TensorBoard/MLflow exports) following the [metric history schema](../../../docs/experiment-records.md#metric-history-schema): at least `run_id, phase, metric, value, step` (plus `unit`, `epoch`, `optimizer_step`, `samples_seen`/`tokens_seen`, `aggregation` where available). Figure conventions: [visualization standard](../../../docs/visualization-standard.md).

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
7. **Interpret** briefly in Markdown, separating observations from explanations (see below).
8. Save figures with the project naming convention; keep the raw histories next to them.

## Special cases

- **Resumed runs:** concatenate segments by global step; mark the resume point; check for duplicated or missing steps around it; a restored LR schedule should continue, not restart (if it restarted, show it).
- **Different run lengths:** plot on a shared step (or samples/tokens) axis without truncating the longer runs; compare at matched budget when making claims.
- **Different dataset sizes:** epochs are not comparable; use samples or tokens seen.
- **Multiple seeds:** align by step; show mean and band (std or CI, with n); a CI needs enough seeds to be meaningful — with 2–3 seeds, show individual runs.
- **Variable logging intervals:** plot each series at its own x positions; never resample silently.

## Observation versus explanation

Describe what the curves show, then state possible causes as hypotheses with the evidence needed to confirm them. Do not attribute a pattern to a specific hyperparameter without a controlled comparison.

| Observation (from curves) | Possible explanations (hypotheses) | Evidence needed |
|---|---|---|
| Train loss ↓, validation loss ↑ after some point | overfitting; train/val distribution difference; leakage in train | regularization or data-size comparison; split audit |
| Both losses high and flat | underfitting; LR too low or too high; bug; frozen parameters | LR sweep; single-batch overfit test; trainable-parameter count |
| Loss becomes NaN/Inf | numerical overflow; bad batch; LR too high | FP32 rerun; inspect batch at failure step; lower LR |
| Sudden spikes | bad samples; LR schedule restarts; optimizer epsilon issues | sample IDs per step; LR curve; scaler history |
| Long plateau, then drop | normal dynamics; warmup end; LR schedule step | LR curve alignment; longer run |
| Sudden metric regression | checkpoint/resume error; data change; evaluation change | resume logs; data fingerprint; evaluation code revision |
| Throughput drops or is erratic; GPU utilization low | data-loading bottleneck; contention with another process | data-loading time per step; concurrent GPU processes |
| Early stopping at epoch k | validation metric stopped improving under the patience rule | the stopping rule and monitored metric from config |
| Gradient norm grows steadily | instability building; LR too high; missing normalization | per-layer gradient norms; LR comparison |

Report as: "Validation loss rises after step 4 200 while training loss falls (observation). This is consistent with overfitting; not yet tested against a regularized run (hypothesis)."

## Missing data

If a metric is missing for some steps/runs, leave gaps (do not interpolate) and note it. Never fabricate missing values.

## Implementation

Use (or create once) the project's shared `plot_training_curves` / `plot_metric_curves` utilities ([scientific-visualization](../scientific-visualization/SKILL.md)); Lispyn's documented `curve`/`defcurve` macros are an option for projects that use Lispyn ([research-macros](../research-macros/SKILL.md)).

## Failure modes

Plotting validation points at training-step indices; mixing per-epoch averages with per-step values without labels; log scale hiding divergence; omitting the LR curve when diagnosing instability.

## Related skills

scientific-visualization, training-stability-debugging, experiment-comparison.
