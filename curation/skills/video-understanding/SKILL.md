---
name: video-understanding
description: "Guides video research — frame sampling, temporal modeling, decoding cost, near-duplicate frames and clip- versus video-level evaluation. Use when the primary input is video."
license: Apache-2.0
metadata:
  family: computer-vision
  version: "0.1.0"
---

# Video Understanding

## Activation

Research clip-based video models with temporal sampling, source-level splits and video-specific evaluation.

## Inputs

Video sources, timestamps, clip labels, task and decode budget. Read project state and inspect reusable utilities before creating new ones.

## Method

1. Inspect metadata, variable frame rates, corruption and label time boundaries.
2. Split by original video, subject/session or scene before clip extraction.
3. Choose frame sampling, stride and temporally consistent augmentation; compare frame-only baseline.
4. Profile decode/IO versus GPU memory and utilization; use lazy decoding and small clips.
5. Evaluate clip/video aggregation or temporal localization metrics and report sampling sensitivity.

## Outputs

Video manifest, temporal split/sampling and evaluation plan.

## Validation and failure modes

Verify timestamps and independent video sources; avoid splitting adjacent frames or assuming fixed FPS. Mark unexecuted checks NOT DONE and unmeasured recommendations UNVALIDATED; measured results must point to actual artifacts.

## Security and reproducibility

Follow the [constitution](../../../CONSTITUTION.md) and [methodology](../../../METHODOLOGY.md). Preserve original data, stay within authorized locations, ask before training, downloads, installs, transfers or resource-consuming runs, and record effective configuration, versions, seeds, split identity, budgets and failures. Reuse validated profiles and shared utilities where appropriate.

## Related skills

[computer-vision](../computer-vision/SKILL.md), [vlm-multimodal](../vlm-multimodal/SKILL.md), [pytorch-dataloader-optimization](../pytorch-dataloader-optimization/SKILL.md).
