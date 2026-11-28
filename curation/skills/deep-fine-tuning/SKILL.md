---
name: deep-fine-tuning
description: "Adapts full or selected pretrained weights with layer-wise learning rates, progressive unfreezing, parameter-group audits and forgetting analysis. Use when full-parameter or selective-layer fine-tuning is chosen; for choosing between full fine-tuning and adapters such as LoRA or QLoRA start with fine-tuning."
license: Apache-2.0
metadata:
  family: fine-tuning
  version: "0.1.0"
---

# Deep Fine Tuning

## Activation

Adapt full or selected pretrained weights using layer-wise learning rates, progressive unfreezing and forgetting analysis; not routine adapter selection.

## Inputs

Base checkpoint, architecture, target/retention data, budget. Read project state and inspect reusable utilities before creating new ones.

## Method

1. Inspect trainable masks, tied weights and normalization buffers; evaluate target baseline.
2. Compare frozen-head or PEFT baseline with selective/full tuning at matched budgets; schedule unfreezing.
3. Define layer-wise LR and optimizer groups; preserve scheduler/state semantics when adding groups.
4. Verify actual updates, frozen parameters/buffers, gradient flow and memory on authorized smoke tests.
5. Measure target improvement and retention independently; save weights/deltas with reload checks.

## Outputs

Layer schedule, parameter audit, configuration and target/retention report.

## Validation and failure modes

Check optimizer membership and frozen statistics. Avoid silently training BatchNorm or describing LoRA as full tuning. Mark unexecuted checks NOT DONE and unmeasured recommendations UNVALIDATED; measured results must point to actual artifacts.

## Security and reproducibility

Follow the [constitution](../../../CONSTITUTION.md) and [methodology](../../../METHODOLOGY.md). Preserve original data, stay within authorized locations, ask before training, downloads, installs, transfers or resource-consuming runs, and record effective configuration, versions, seeds, split identity, budgets and failures. Reuse validated profiles and shared utilities where appropriate.

## Related skills

[fine-tuning](../fine-tuning/SKILL.md), [model-inspection](../model-inspection/SKILL.md), [gpu-memory-optimization](../gpu-memory-optimization/SKILL.md), [checkpoint-and-resume](../checkpoint-and-resume/SKILL.md).
