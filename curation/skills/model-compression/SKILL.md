---
name: model-compression
description: Reduces model size, memory and latency through post-training quantization, quantization-aware training, pruning (unstructured and structured) and sparsity, with accuracy-versus-efficiency evaluation on the target hardware. Use when a model must be smaller or faster, or when studying compression trade-offs. For training a smaller student from a teacher use knowledge-distillation; for exporting to deployment formats use model-export-and-inference.
license: Apache-2.0
metadata:
  family: post-training
  version: "0.1.0"
---

# Model compression

## Activation

Deployment constraints; latency/memory targets; research on efficiency trade-offs.

## Options

| Technique | Effect | Caveats |
|---|---|---|
| Post-training quantization (INT8, 4-bit weight-only) | memory ↓, often latency ↓ | needs calibration data; accuracy impact varies by layer; speedup depends on kernels available on the target hardware |
| Quantization-aware training | better accuracy at low bit-width | extra training; fake-quant ops |
| Unstructured pruning | parameter count ↓ | rarely speeds up dense hardware without sparse kernels |
| Structured pruning (channels, heads, layers) | real speedups | larger accuracy impact; fine-tune after pruning |
| Semi-structured sparsity (e.g. 2:4) | speedups on supporting GPUs | hardware/kernel-specific |
| Distillation | smaller student | see [knowledge-distillation](../knowledge-distillation/SKILL.md) |

## Method

1. Define targets: memory, latency (batch size, sequence length, hardware), acceptable quality drop.
2. Measure the uncompressed baseline on the **target** hardware with a proper benchmark (warm-up, synchronization, multiple repetitions).
3. Apply one technique at a time; evaluate quality on the validation set and efficiency on the target.
4. Plot a Pareto frontier (quality vs. latency/memory).
5. Confirm the chosen point on the test set once.

## Failure modes

Reporting parameter reduction as speedup; benchmarking on different hardware than deployment; calibration data from the test set.

## Related skills

benchmarking-and-ablation, model-evaluation, hardware-environments.
