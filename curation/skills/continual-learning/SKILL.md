---
name: continual-learning
description: "Guides continual and lifelong learning — sequential tasks or data streams, replay and regularization methods, task- versus class-incremental protocols and forgetting metrics. Use when a model is trained on a sequence of tasks or distributions and earlier performance must be measured or preserved."
license: Apache-2.0
metadata:
  family: continual-learning
  version: "0.1.0"
---

# Continual Learning

## Activation

Study sequential learning, forgetting and transfer under declared task-information and replay budgets.

## Inputs

Task sequence, replay policy, inference task IDs and metrics. Read project state and inspect reusable utilities before creating new ones.

## Method

1. Declare class/task/domain-incremental setting and freeze evaluation sets.
2. Compare sequential tuning, replay and joint reference if feasible with matched budgets.
3. Choose replay, regularization or parameter isolation; never replay held-out examples.
4. Record per-task accuracy after each stage and defined forgetting/transfer metrics.
5. Assess ordering and seed sensitivity, memory and prior/current task tradeoffs.

## Outputs

Task sequence, resource policy and performance matrix.

## Validation and failure modes

Verify chronological data availability and task-ID policy; avoid reporting only last-task accuracy or unlimited replay. Mark unexecuted checks NOT DONE and unmeasured recommendations UNVALIDATED; measured results must point to actual artifacts.

## Security and reproducibility

Follow the [constitution](../../../CONSTITUTION.md) and [methodology](../../../METHODOLOGY.md). Preserve original data, stay within authorized locations, ask before training, downloads, installs, transfers or resource-consuming runs, and record effective configuration, versions, seeds, split identity, budgets and failures. Reuse validated profiles and shared utilities where appropriate.

## Related skills

[deep-fine-tuning](../deep-fine-tuning/SKILL.md), [experiment-tracking](../experiment-tracking/SKILL.md), [statistical-analysis](../statistical-analysis/SKILL.md).
