---
name: model-export-and-inference
description: "Exports trained models to deployment formats and verifies inference — serialization, format conversion, numerical equivalence against the source model and latency/memory measurement on target hardware. Use when a model must run outside the training code or on another runtime."
license: Apache-2.0
metadata:
  family: deployment
  version: "0.1.0"
---

# Model Export And Inference

## Activation

Export model artifacts and validate inference preprocessing, numerical equivalence and latency on a target runtime.

## Inputs

Checkpoint, config, runtime, inputs and license. Read project state and inspect reusable utilities before creating new ones.

## Method

1. Establish eval-mode reference inference with matching preprocessing and output tolerance.
2. Choose native/safetensors/ONNX or another supported format; check operators and dynamic shapes.
3. Preserve model config, tokenizer/processor, labels, adapter identity and licensing.
4. Validate reloaded/exported outputs across representative shapes and edge cases when authorized.
5. Measure warm/cold latency, throughput and memory on target hardware with matched batch/precision; report unsupported paths.

## Outputs

Export manifest, inference contract and equivalence report.

## Validation and failure modes

Verify reload and preprocessing parity before claiming export success; parameter count alone is not latency evidence. Mark unexecuted checks NOT DONE and unmeasured recommendations UNVALIDATED; measured results must point to actual artifacts.

## Security and reproducibility

Follow the [constitution](../../../CONSTITUTION.md) and [methodology](../../../METHODOLOGY.md). Preserve original data, stay within authorized locations, ask before training, downloads, installs, transfers or resource-consuming runs, and record effective configuration, versions, seeds, split identity, budgets and failures. Reuse validated profiles and shared utilities where appropriate.

## Related skills

[model-inspection](../model-inspection/SKILL.md), [model-compression](../model-compression/SKILL.md), [benchmarking-and-ablation](../benchmarking-and-ablation/SKILL.md).
