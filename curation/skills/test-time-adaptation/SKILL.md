---
name: test-time-adaptation
description: "Design controlled adaptation during inference on unlabeled target inputs; use for test-time updates rather than ordinary fixed-model evaluation."
license: Apache-2.0
metadata:
  family: deep-learning
  version: "0.1.0"
---

# test-time-adaptation

## Activation

Design controlled adaptation during inference on unlabeled target inputs; use for test-time updates rather than ordinary fixed-model evaluation.

## Method

1. Define deployment stream, allowed target information and whether adaptation is episodic or continual; establish frozen model baseline.
2. Separate development shifts from final test stream; no target labels for adaptation unless task explicitly defines supervised adaptation separately.
3. Specify update objective, trainable subset, normalization, reset policy, order and compute budget; guard against collapse and drift.
4. Evaluate online in chronological order using declared predict-before/after-update policy; report performance, latency, memory and forgetting across shifts.
5. Compare to frozen and simple normalization baselines; document failure/reset triggers and avoid adapting to future inputs unavailable at deployment.

## Outputs and validation

Adaptation contract, stream evaluation and drift report. Check no hidden test labels, future batches or unfair reset policies. Mark unexecuted checks NOT DONE and estimates UNVALIDATED; cite actual project artifacts for measured claims.

## Boundaries

Follow the canonical constitution and project permissions. Preserve original data, record effective configuration, versions and evidence, and obtain authorization before resource-consuming execution or transfers. Resolve the following links from the canonical checkout.

## Related skills

[continual-learning](../continual-learning/SKILL.md), [out-of-distribution-detection](../out-of-distribution-detection/SKILL.md), [deep-fine-tuning](../deep-fine-tuning/SKILL.md).
