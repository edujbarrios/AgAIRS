# Protocol: evaluation, ablation studies and experiment comparison

**Purpose.** Judge models and components fairly, with uncertainty, on comparable records.

**Preconditions.** Evaluation contract defined; runs recorded with standardized metadata.

**Relevant skills.** model-evaluation, benchmarking-and-ablation, experiment-comparison, statistical-analysis, training-curves.

**Required inputs.** Experiment records and metric histories; evaluation plan; seeds.

## Stages

1. **Comparability audit** — dataset version, split, metric implementation, evaluation procedure, budget, tuning effort, seeds, hardware/precision.
2. **Evaluation** — compute metrics on validation for selection; slices; calibration; robustness where relevant.
3. **Ablations** — one component removed/replaced at a time from the full method, same seeds and budget.
4. **Statistics** — method per [statistical-analysis](../curation/skills/statistical-analysis/SKILL.md); CIs; multiplicity control when many comparisons.
5. **Comparison artifacts** — tables (mean ± spread, CI, n, cost), overlaid curves, Pareto plots.
6. **Error analysis** — for the selected model.
7. **Test evaluation** — once, for the final selection; record access.
8. **Report** — [EXPERIMENT_COMPARISON.md](../templates/EXPERIMENT_COMPARISON.md), [ABLATION_REPORT.md](../templates/ABLATION_REPORT.md).

## Decision criteria

A configuration "wins" only by the pre-specified decision rule; otherwise report inconclusive.

## Expected outputs

Comparison and ablation reports, figures, updated hypotheses.

## Validation criteria

Comparability checklist passed or deviations labelled; uncertainty reported; test used once.

## Failure handling

Incomparable runs → re-run under matched conditions if budget allows, otherwise label.

## Resource considerations

Seeds multiply cost; prioritize seeds for top candidates.

## Security considerations

None beyond data handling rules.

## Completion criteria

Conclusions per hypothesis with evidence labels.
