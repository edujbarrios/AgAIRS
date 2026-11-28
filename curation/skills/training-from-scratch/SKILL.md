---
name: training-from-scratch
description: "Trains randomly initialized models — initialization, recipe selection, learning-rate sanity sweeps, baselines and long-run monitoring. Use when no pretrained weights are used; for adapting pretrained weights use fine-tuning."
license: Apache-2.0
metadata:
  family: deep-learning
  version: "0.1.0"
---

# Training From Scratch

## Activation

Train randomly initialized networks with controlled initialization, data and compute budgets; use when no pretrained weights are intended.

## Inputs

Architecture, data split, objective, budget and hardware profile. Read project state and inspect reusable utilities before creating new ones.

## Method

1. Define initialization, normalization, objective and baseline; record parameter count and sample/token budget.
2. Reuse validated hardware settings or propose bounded profiling; choose optimizer, scheduler and effective batch size.
3. Check finite forward/backward passes, expected loss scale and ability to learn a small batch where appropriate.
4. With authorization, log actual updates, LR, sample counts, validation and checkpoints; stop on budget.
5. Compare with matched baselines and multiple seeds when justified.

## Outputs

Training plan, smoke-test evidence, metric history and checkpoints.

## Validation and failure modes

Check initialization provenance, real parameter updates and independent validation. Avoid treating tiny-batch learning as generalization. Mark unexecuted checks NOT DONE and unmeasured recommendations UNVALIDATED; measured results must point to actual artifacts.

## Security and reproducibility

Follow the [constitution](../../../CONSTITUTION.md) and [methodology](../../../METHODOLOGY.md). Preserve original data, stay within authorized locations, ask before training, downloads, installs, transfers or resource-consuming runs, and record effective configuration, versions, seeds, split identity, budgets and failures. Reuse validated profiles and shared utilities where appropriate.

## Related skills

[neural-architecture-design](../neural-architecture-design/SKILL.md), [training-profiling](../training-profiling/SKILL.md), [checkpoint-and-resume](../checkpoint-and-resume/SKILL.md), [training-curves](../training-curves/SKILL.md).
