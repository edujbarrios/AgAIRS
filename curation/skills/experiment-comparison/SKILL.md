---
name: experiment-comparison
description: Organizes experiments and compares them fairly using standardized metadata and machine-readable metric histories — experiment identifiers, architecture, dataset version, seed, training profile, hyperparameters, duration, parameter count, peak memory and metrics — producing comparison tables and figures with variability across seeds while preventing comparisons across incompatible datasets, splits, metrics or budgets. Use when more than one run exists or when deciding which configuration is better.
license: Apache-2.0
metadata:
  family: reproducibility
  version: "0.1.0"
---

# Experiment comparison

## Activation

Two or more runs; architecture, optimizer, LR, batch size, preprocessing, fine-tuning method, seed, regularization or hardware comparisons.

## Experiment record (one per run)

Identifiers, run metadata and the metric history schema are defined once in [docs/experiment-records.md](../../../docs/experiment-records.md); [experiment-tracking](../experiment-tracking/SKILL.md) creates the records, this skill reads them. For comparison, also make sure each run's metadata contains `parameter_count`, `peak_memory`, best and final validation metrics, and (once) the final evaluation metrics with their split.

Schema: [METRICS_SCHEMA.md](../../../templates/METRICS_SCHEMA.md); [declarative example](../../../templates/declarative/metrics-schema.example.json). Tools like MLflow or DVC can store these if the project uses them.

## Comparability checklist (before comparing)

- [ ] Same dataset version and split?
- [ ] Same metric implementation and definition?
- [ ] Same evaluation procedure (preprocessing, decoding, thresholds)?
- [ ] Comparable budget (steps/tokens/epochs/wall-clock) — or difference stated?
- [ ] Same tuning effort for each arm?
- [ ] Seeds: how many per arm; matched?
- [ ] Hardware/precision differences that may affect results?

If any fails, either fix it or label the comparison as non-equivalent.

## Outputs

- Comparison table: one row per configuration, mean ± spread over seeds, CI, n, cost (time, memory, parameters).
- Figures: overlaid training curves (consistent colors per experiment), metric comparison with error bars, Pareto front for quality vs. cost.
- Written conclusion with statistical method ([statistical-analysis](../statistical-analysis/SKILL.md)).
- Template: [EXPERIMENT_COMPARISON.md](../../../templates/EXPERIMENT_COMPARISON.md).

## Failure modes

Comparing best-of-many-seeds vs. single seed; mixing validation and test; comparing runs from before and after a data fix; colors changing meaning between figures.

## Related skills

statistical-analysis, training-curves, scientific-visualization, reproducibility.
