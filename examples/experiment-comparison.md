# Example: experiment comparison

> Instructional walkthrough. No real runs or results.

**Objective.** Decide whether a candidate configuration is better than the baseline, using only real logged metrics.

```text
Use review mode. Compare the runs in experiments/E3 and experiments/E4 using
their logged metric histories. Check comparability first (data version, split,
budget, profile, seeds). Plot training and validation curves with the shared
plotting utilities and report differences with confidence intervals.
```

| | |
|---|---|
| Profile · mode | deep-learning · review |
| Skills | `experiment-comparison`, `statistical-analysis`, `training-curves`, `scientific-visualization` |
| Permissions | read-only; write a comparison report and figures in the project |

**Stages.** Load run metadata and metric histories ([records](../docs/experiment-records.md)) → comparability checklist → curves on a shared step axis with seed bands → comparison table (mean, spread, CI, n, cost) → statistical test chosen per [statistical-analysis](../curation/skills/statistical-analysis/SKILL.md) → conclusion per hypothesis with evidence labels.

**Artifacts.** `EXPERIMENT_COMPARISON.md`, comparison figures.

**Resources.** None beyond reading files.

**Validation criteria.** Deviations from comparability labelled; observations separated from explanations; test-set usage stated.

**Failure modes.** Best seed vs. single seed; mixing validation and test numbers; comparing runs from before and after a data fix.

**Follow-up prompts.**

```text
The comparison is inconclusive with 3 seeds — how many more would we need?
Write the result into HYPOTHESES.md and DECISIONS.md.
```
