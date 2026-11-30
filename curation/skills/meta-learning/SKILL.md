---
name: meta-learning
description: "Research learning-to-learn and few-shot adaptation across task distributions with episodic splits and comparable adaptation budgets."
license: Apache-2.0
metadata:
  family: deep-learning
  version: "0.1.0"
---

# meta-learning

## Activation

Research learning-to-learn and few-shot adaptation across task distributions with episodic splits and comparable adaptation budgets.

## Method

1. Define task distribution, support/query sets, adaptation objective and meta-train/validation/test task boundaries.
2. Compare simple transfer, nearest/prototypical baselines and task-specific training where feasible.
3. Select episodic or gradient-based method; record inner/outer loop steps, class sampling, adaptation compute and initialization.
4. Prevent overlap across held-out tasks/entities and tune only meta-validation; evaluate repeated episodes and confidence intervals accounting for task dependence.
5. Report sensitivity to shot count, domain shift and adaptation cost; distinguish memorization from adaptation.

## Outputs and validation

Task split, episode specification and few-shot report. Verify support/query disjointness and comparable adaptation budgets. Mark unexecuted checks NOT DONE and estimates UNVALIDATED; cite actual project artifacts for measured claims.

## Boundaries

Follow the canonical constitution and project permissions. Preserve original data, record effective configuration, versions and evidence, and obtain authorization before resource-consuming execution or transfers. Resolve the following links from the canonical checkout.

## Related skills

[self-supervised-learning](../self-supervised-learning/SKILL.md), [deep-fine-tuning](../deep-fine-tuning/SKILL.md), [statistical-analysis](../statistical-analysis/SKILL.md).
