---
name: model-merging
description: "Research merging compatible trained checkpoints or adapters using weight interpolation, task vectors or other merge algorithms. Use for weight-space combination, not distillation or inference ensembles."
license: Apache-2.0
metadata:
  family: post-training
  version: "0.1.0"
---

# model-merging

## Activation

Research merging compatible trained checkpoints or adapters using weight interpolation, task vectors or other merge algorithms. Use for weight-space combination, not distillation or inference ensembles.

## Method

1. Inspect source checkpoint identities, licenses, architecture/config, tokenizer and tensor keys; define merge objective and held-out per-task evaluation.
2. Verify shared base and alignment assumptions; do not average incompatible tensors or silently skip keys. For adapters inspect target modules, rank and scaling.
3. Compare individual models, simple interpolation and relevant merge method on validation only; record coefficients, dtype and exact sources. Keep original checkpoints read-only.
4. Validate tensor shapes, finite weights and reload, then evaluate retention and target tasks with matched settings; document conflicts and memory cost.
5. If no compatible base or alignment evidence exists, propose distillation or an ensemble instead of forcing a merge.

## Outputs and validation

Merge specification, compatibility audit and per-task comparison. Verify identities, no accidental source overwrite, no test-driven coefficient selection. Mark unexecuted checks NOT DONE and estimates UNVALIDATED; cite actual project artifacts for measured claims.

## Boundaries

Follow the canonical constitution and project permissions. Preserve original data, record effective configuration, versions and evidence, and obtain authorization before resource-consuming execution or transfers. Resolve the following links from the canonical checkout.

## Related skills

[model-inspection](../model-inspection/SKILL.md), [knowledge-distillation](../knowledge-distillation/SKILL.md), [model-evaluation](../model-evaluation/SKILL.md).
