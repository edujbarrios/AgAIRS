---
name: graph-neural-networks
description: "Guides graph learning research — message-passing GNNs, node, edge and graph tasks, transductive versus inductive splits, over-smoothing and graph-specific evaluation. Use when data are graphs or relational structures."
license: Apache-2.0
metadata:
  family: graph-learning
  version: "0.1.0"
---

# Graph Neural Networks

## Activation

Design node, edge and graph prediction with explicit inductive/transductive splits and message-passing leakage controls.

## Inputs

Graph schema, edge semantics, task, scale and split contract. Read project state and inspect reusable utilities before creating new ones.

## Method

1. Inspect directedness, attributes, duplicates, degrees and observed/inferred edges.
2. Declare inductive/transductive setting; remove held-out positive edges from link-prediction message passing and choose negatives consistently.
3. Compare non-graph and simple message-passing baselines; choose sampling based on scale.
4. Check permutation behavior, isolated nodes, shapes, oversmoothing and memory.
5. Record graph/split fingerprints, sampler settings and seed variability; use realistic task metrics.

## Outputs

Graph manifest, split policy and evaluation.

## Validation and failure modes

Test hand-built graphs; avoid reverse-edge leakage, future edges and false inductive claims. Mark unexecuted checks NOT DONE and unmeasured recommendations UNVALIDATED; measured results must point to actual artifacts.

## Security and reproducibility

Follow the [constitution](../../../CONSTITUTION.md) and [methodology](../../../METHODOLOGY.md). Preserve original data, stay within authorized locations, ask before training, downloads, installs, transfers or resource-consuming runs, and record effective configuration, versions, seeds, split identity, budgets and failures. Reuse validated profiles and shared utilities where appropriate.

## Related skills

[neural-architecture-design](../neural-architecture-design/SKILL.md), [dataset-splitting-and-versioning](../dataset-splitting-and-versioning/SKILL.md), [model-evaluation](../model-evaluation/SKILL.md).
