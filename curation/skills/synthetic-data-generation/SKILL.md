---
name: synthetic-data-generation
description: "Design and validate synthetic training data, simulation, augmentation or teacher-generated examples with provenance and contamination checks. Use when creating new samples, not simply annotating existing ones."
license: Apache-2.0
metadata:
  family: datasets
  version: "0.1.0"
---

# synthetic-data-generation

## Activation

Design and validate synthetic training data, simulation, augmentation or teacher-generated examples with provenance and contamination checks. Use when creating new samples, not simply annotating existing ones.

## Method

1. Define target distribution, missing coverage, permitted generator and realistic baseline; assess licenses, privacy and consent constraints.
2. Split real data first; keep evaluation examples and near-duplicates out of generation prompts and generator tuning. Record generator revision, seeds, sampling and filters.
3. Generate only within authorized resources; maintain synthetic/real flags, source lineage and quality checks for label consistency, diversity, artifacts and bias.
4. Compare real-only versus real-plus-synthetic (and synthetic-only if relevant) at matched training budgets on independent real evaluation data.
5. Inspect failure cases, memorization and distribution shift; retain raw provenance, avoid presenting synthetic labels as verified ground truth.

## Outputs and validation

Generation plan, provenance manifest, quality report and ablation. Do not claim privacy merely because data are synthetic. Mark unexecuted checks NOT DONE and estimates UNVALIDATED; cite actual project artifacts for measured claims.

## Boundaries

Follow the canonical constitution and project permissions. Preserve original data, record effective configuration, versions and evidence, and obtain authorization before resource-consuming execution or transfers. Resolve the following links from the canonical checkout.

## Related skills

[dataset-annotation](../dataset-annotation/SKILL.md), [dataset-profiling](../dataset-profiling/SKILL.md), [generative-modeling](../generative-modeling/SKILL.md).
