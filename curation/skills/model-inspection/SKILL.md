---
name: model-inspection
description: "Inspects an unfamiliar checkpoint or pretrained model safely — architecture, module names, parameter counts, tokenizer or processor, configuration, licence and serialization format — before use. Use when receiving or loading a model whose structure or provenance is not yet known."
license: Apache-2.0
metadata:
  family: neural-architecture-design
  version: "0.1.0"
---

# Model Inspection

## Activation

Inspect unfamiliar existing model architecture, parameter groups and checkpoint compatibility before adaptation or inference.

## Inputs

Authorized checkpoint/config, framework, model task and license. Read project state and inspect reusable utilities before creating new ones.

## Method

1. Read safe metadata first: architecture, processor/tokenizer, keys, shapes, dtypes and shards.
2. Prefer safe tensor formats; never deserialize untrusted pickle or enable remote code without review and authorization.
3. Count unique parameters, tied weights, buffers and trainable subsets; distinguish storage and compute dtype.
4. Compare expected and actual keys/shapes, adapters and base identity; report mismatches explicitly.
5. When authorized, verify a minimal eval forward pass and record fingerprint, license and input/output contract.

## Outputs

Model inventory, parameter counts, safe loading plan and compatibility report.

## Validation and failure modes

Do not trust filenames, ignore missing keys or count tied weights twice; do not disclose private samples. Mark unexecuted checks NOT DONE and unmeasured recommendations UNVALIDATED; measured results must point to actual artifacts.

## Security and reproducibility

Follow the [constitution](../../../CONSTITUTION.md) and [methodology](../../../METHODOLOGY.md). Preserve original data, stay within authorized locations, ask before training, downloads, installs, transfers or resource-consuming runs, and record effective configuration, versions, seeds, split identity, budgets and failures. Reuse validated profiles and shared utilities where appropriate.

## Related skills

[research-security](../research-security/SKILL.md), [neural-architecture-design](../neural-architecture-design/SKILL.md), [deep-fine-tuning](../deep-fine-tuning/SKILL.md).
