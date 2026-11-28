---
name: self-supervised-learning
description: "Guides self-supervised and representation learning — contrastive, masked and predictive objectives, augmentation design, collapse detection and linear-probe or fine-tuning evaluation. Use when learning from unlabeled data before a downstream task."
license: Apache-2.0
metadata:
  family: deep-learning
  version: "0.1.0"
---

# Self Supervised Learning

## Activation

Learn representations from unlabeled data using contrastive or masked/noncontrastive objectives with collapse and downstream checks.

## Inputs

Corpus, downstream tasks, invariances and budget. Read project state and inspect reusable utilities before creating new ones.

## Method

1. Define pretext objective and split downstream evaluation sources before pretraining where contamination matters.
2. Choose contrastive/masked/noncontrastive objective; compare random and pretrained/supervised baselines as appropriate.
3. Design valid augmentations, positive/negative sampling, temperature or mask; monitor representation variance/collapse.
4. Evaluate frozen probes or matched fine-tuning with train-only fitting and separate validation.
5. Report quality, robustness, pretraining overlap and compute, including failed objectives.

## Outputs

Pretraining plan, representation diagnostics and downstream metrics.

## Validation and failure modes

Check augmentation validity, target masking and collapse; avoid fitting probes on test labels. Mark unexecuted checks NOT DONE and unmeasured recommendations UNVALIDATED; measured results must point to actual artifacts.

## Security and reproducibility

Follow the [constitution](../../../CONSTITUTION.md) and [methodology](../../../METHODOLOGY.md). Preserve original data, stay within authorized locations, ask before training, downloads, installs, transfers or resource-consuming runs, and record effective configuration, versions, seeds, split identity, budgets and failures. Reuse validated profiles and shared utilities where appropriate.

## Related skills

[training-from-scratch](../training-from-scratch/SKILL.md), [custom-loss-functions](../custom-loss-functions/SKILL.md), [model-evaluation](../model-evaluation/SKILL.md).
