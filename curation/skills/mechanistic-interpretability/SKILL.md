---
name: mechanistic-interpretability
description: "Investigates internal mechanisms of trained networks — probing, activation patching, attribution and circuit analysis — with method validation on known behaviors. Use when the question is how a model computes something, not only how well it performs."
license: Apache-2.0
metadata:
  family: interpretability
  version: "0.1.0"
---

# Mechanistic Interpretability

## Activation

Test hypotheses about internal mechanisms using probes, ablations and activation patching with controls.

## Inputs

Model revision, behavioral contrast, examples and compute budget. Read project state and inspect reusable utilities before creating new ones.

## Method

1. Define measurable behavior and competing hypotheses; align layers/tokens/units.
2. Collect activations with minimal hooks; separate discovery and confirmation data.
3. Use probes as exploratory evidence; test causal interventions with clean/corrupted and matched magnitude controls.
4. Include random locations, negative controls and alternative baselines; consider off-distribution effects.
5. Replicate on held-out examples and report uncertainty and intervention sensitivity.

## Outputs

Hypothesis, intervention design and controlled results.

## Validation and failure modes

Distinguish decodability from causal necessity/sufficiency; avoid cherry-picking and unbounded activation storage. Mark unexecuted checks NOT DONE and unmeasured recommendations UNVALIDATED; measured results must point to actual artifacts.

## Security and reproducibility

Follow the [constitution](../../../CONSTITUTION.md) and [methodology](../../../METHODOLOGY.md). Preserve original data, stay within authorized locations, ask before training, downloads, installs, transfers or resource-consuming runs, and record effective configuration, versions, seeds, split identity, budgets and failures. Reuse validated profiles and shared utilities where appropriate.

## Related skills

[model-inspection](../model-inspection/SKILL.md), [statistical-analysis](../statistical-analysis/SKILL.md), [benchmarking-and-ablation](../benchmarking-and-ablation/SKILL.md).
