---
name: scientific-reporting
description: Writes honest, structured research reports, model cards, limitation sections and research journals from real experiment records. Use when summarizing findings, producing a final report or model card, or communicating results to the user; enforces evidence labels (measured, estimated, hypothesized, not done) and traceability of every number to an artifact.
license: Apache-2.0
metadata:
  family: scientific-reporting
  version: "0.1.0"
---

# Scientific reporting

## Activation

Final or interim reports, model cards, dataset cards summaries, answering "what did we find?".

## Rules

1. Every number cites its artifact (file path, run ID, notebook cell).
2. Label claims: **MEASURED**, **ESTIMATED** (method), **HYPOTHESIS**, **NOT DONE**.
3. Report uncertainty (n, spread, CI) and the replication unit.
4. Report negative and inconclusive results.
5. Separate validation-based selection from test-set results; state how many times the test set was used.
6. State limitations: data coverage, distribution shift, compute budget, single-hardware results, generated (non-ground-truth) labels.
7. Do not claim optimality, generality or reproducibility beyond the evidence.

## Structure (final report)

1. Objective and decision informed
2. Data (versions, splits, fingerprints, licences)
3. Methods (models, training profiles, hyperparameters)
4. Experiments (table of all runs, including failures)
5. Results (tables with uncertainty; key figures)
6. Error analysis
7. Conclusions per hypothesis (supported / refuted / inconclusive)
8. Limitations
9. Reproducibility (how to regenerate; environment)
10. Next steps

Template: [templates/FINAL_REPORT.md](../../../templates/FINAL_REPORT.md). Model cards: [templates/MODEL_CARD.md](../../../templates/MODEL_CARD.md).

## Style

Professional, concise, precise. Prefer tables for numbers and short paragraphs for interpretation. Avoid promotional adjectives.

## Failure modes

Rounding that hides differences; mixing validation and test numbers in one table without labels; reporting the best seed only; figures without units or captions.

## Related skills

statistical-analysis, experiment-comparison, reproducibility, scientific-visualization.
