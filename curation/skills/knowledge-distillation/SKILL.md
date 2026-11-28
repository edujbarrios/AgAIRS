---
name: knowledge-distillation
description: "Transfers behavior or representations from a teacher to a student model — soft-target, feature and sequence-level distillation, temperature handling, teacher provenance and quality-versus-efficiency evaluation. Use whenever a teacher model's outputs train a student; this is the single owner of distillation in AgAIRS (model-compression and post-training-alignment route here)."
license: Apache-2.0
metadata:
  family: post-training
  version: "0.1.0"
---

# Knowledge Distillation

## Activation

Transfer teacher behavior or representations to a student with explicit target alignment and quality/efficiency evaluation.

## Inputs

Teacher/student identity, authorized data, target runtime and baseline. Read project state and inspect reusable utilities before creating new ones.

## Method

1. Evaluate teacher and independently trained student baseline; define task and deployment budget.
2. Choose hard labels, soft logits or features/sequence targets; verify label/tokenizer alignment and masks.
3. Define supervised/distillation objectives and temperature scaling including gradient compensation as appropriate; teacher in eval mode and frozen.
4. Generate targets only on authorized data; record teacher revision, settings, provenance and cache privacy.
5. Compare quality and actual latency/memory on target hardware; report tradeoffs and failure cases.

## Outputs

Teacher/student manifest, objective, target provenance and comparison.

## Validation and failure modes

Check KL direction/reduction, teacher frozen state and independent test; avoid incompatible logits or unmeasured speedup. Mark unexecuted checks NOT DONE and unmeasured recommendations UNVALIDATED; measured results must point to actual artifacts.

## Security and reproducibility

Follow the [constitution](../../../CONSTITUTION.md) and [methodology](../../../METHODOLOGY.md). Preserve original data, stay within authorized locations, ask before training, downloads, installs, transfers or resource-consuming runs, and record effective configuration, versions, seeds, split identity, budgets and failures. Reuse validated profiles and shared utilities where appropriate.

## Related skills

[custom-loss-functions](../custom-loss-functions/SKILL.md), [model-compression](../model-compression/SKILL.md), [model-export-and-inference](../model-export-and-inference/SKILL.md).
