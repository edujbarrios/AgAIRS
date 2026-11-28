---
name: neural-architecture-search
description: "Searches network topologies within a bounded space — search spaces, random, evolutionary and weight-sharing strategies, proxy evaluation and rank-correlation checks, matched-budget comparison. Use when the architecture itself is searched; for training hyperparameters use hyperparameter-optimization."
license: Apache-2.0
metadata:
  family: optimization
  version: "0.1.0"
---

# Neural Architecture Search

## Activation

Search over network topology, operators, widths or depths under a fixed budget; distinct from training hyperparameter search.

## Inputs

Search space, baseline, objectives and resource budget. Read project state and inspect reusable utilities before creating new ones.

## Method

1. Constrain valid shapes, operators, parameter count and latency; define random-search baseline.
2. Separate search validation from final test; choose random, evolutionary or multi-fidelity search.
3. Track all trials and consumed compute including failures; label weight-sharing proxy scores.
4. Independently retrain finalists with comparable initialization, data and seeds; benchmark target hardware.
5. Report search cost, Pareto tradeoffs, uncertainty and negative trials.

## Outputs

Search-space definition, trial ledger and independent candidate report.

## Validation and failure modes

Verify valid topology and comparable budgets; never select by final test or claim proxy rankings are definitive. Mark unexecuted checks NOT DONE and unmeasured recommendations UNVALIDATED; measured results must point to actual artifacts.

## Security and reproducibility

Follow the [constitution](../../../CONSTITUTION.md) and [methodology](../../../METHODOLOGY.md). Preserve original data, stay within authorized locations, ask before training, downloads, installs, transfers or resource-consuming runs, and record effective configuration, versions, seeds, split identity, budgets and failures. Reuse validated profiles and shared utilities where appropriate.

## Related skills

[hyperparameter-optimization](../hyperparameter-optimization/SKILL.md), [neural-architecture-design](../neural-architecture-design/SKILL.md), [benchmarking-and-ablation](../benchmarking-and-ablation/SKILL.md).
