# Protocol: model training (classical ML and CNN training)

**Purpose.** Train models with valid baselines, leakage-safe evaluation, reusable code and recorded configuration.

**Preconditions.** Gate G1 (data) and G2 (design) passed: data profiled and split; hypothesis, metric, baseline and budget recorded.

**Relevant skills.** classical-ml, computer-vision, neural-architecture-design, training-profiling, reusable-research-code, training-curves, model-evaluation, reproducibility.

**Required inputs.** Split manifests; evaluation plan; resource budget; training profile (or authorization to profile).

## §A Classical machine learning

1. Trivial baseline → linear model → tree ensemble, each in a full preprocessing pipeline.
2. Cross-validation respecting groups/time; bounded tuning (nested CV if reporting tuned CV score).
3. Evaluate on validation; error analysis; calibration if probabilities matter.
4. Final test evaluation once; record.

## §B CNN training

1. Implement dataset/transforms in `src/data/`, model in `src/models/` (or reuse existing).
2. Validate architecture on a tiny batch ([checklist](../curation/skills/neural-architecture-design/references/validation-checklist.md)); overfit one batch.
3. Load or create a training profile ([PyTorch configuration protocol](pytorch-training-configuration.md)).
4. LR sanity sweep (short runs) if no prior recipe.
5. Train baseline (e.g. pretrained backbone fine-tune) with ≥1 seed for exploration, ≥3 for claims; log per-step metrics.
6. Train candidates under identical profile and budget.
7. Plot training curves; evaluate on validation; error analysis.
8. Confirm the selected model on test once.

## Decision criteria

Proceed from baseline to more complex models only if the baseline leaves meaningful headroom; stop a run early by predefined rules (divergence, no improvement for N evaluations).

## Expected outputs

Experiment records, metric histories, checkpoints (best + last), training curves, evaluation report, updated `STATE.md`.

## Validation criteria

Baselines present; validation/test separation intact; seeds recorded; profile cited; figures from real logs.

## Failure handling

NaN/divergence → [training-stability-debugging](../curation/skills/training-stability-debugging/SKILL.md); OOM → [gpu-memory-optimization](../curation/skills/gpu-memory-optimization/SKILL.md); interruptions → resume from checkpoint and annotate curves.

## Resource considerations

Smoke test before long runs; checkpoint regularly; respect budget; disk space for checkpoints.

## Security considerations

Pretrained weights from trusted sources, safetensors preferred; no downloads without authorization.

## Completion criteria

Hypothesis evaluated with uncertainty; results and failures logged; reproducibility record complete.
