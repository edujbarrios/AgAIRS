---
name: hardware-environments
description: Inspects and adapts research to the actual computing environment — CPU-only machines, NVIDIA CUDA, AMD ROCm, Apple Silicon with MPS or MLX, Intel accelerators, multi-GPU nodes, HPC clusters with SLURM, Google Colab, Kaggle, remote SSH and cloud GPU instances — including RAM, storage, checkpointing and recovery from interruptions, without provisioning resources or consuming credits. Use during setup, when hardware changes, or when planning where and how a job should run.
license: Apache-2.0
metadata:
  family: hardware
  version: "0.1.0"
---

# Hardware and computing environments

## Activation

Setup; "what can I run here?"; moving to a cluster or notebook service; interrupted jobs.

## Inspection (record in `HARDWARE_PROFILE.md`)

CPU model, physical/logical cores, usable cores (quotas/affinity); RAM; storage type, free space and read throughput of data locations; accelerators (model, memory, compute capability, count, interconnect); driver and runtime versions; PyTorch build (CUDA/ROCm/MPS/CPU); other frameworks (JAX, TensorFlow, MLX). Commands: [SETUP.md §6](../../../SETUP.md).

## Environment notes

| Environment | Key considerations |
|---|---|
| CPU only | prefer classical ML, small models, frozen-feature approaches; control threads; quantized inference |
| NVIDIA CUDA | match PyTorch CUDA build with driver capability; precision support by compute capability |
| AMD ROCm | PyTorch ROCm builds use the `cuda` device API; check ROCm version support for the GPU; some kernels/extensions are CUDA-only |
| Apple Silicon (MPS) | unified memory shared with the OS; op coverage varies by version; no CUDA extensions |
| Apple Silicon (MLX) | separate framework with its own APIs and model ecosystem; choose it deliberately; not interchangeable with PyTorch code |
| Intel GPUs/accelerators | `torch.xpu` in recent PyTorch, or vendor extensions; verify support |
| Multi-GPU | see [distributed-training](../distributed-training/SKILL.md) |
| HPC / SLURM | jobs via batch scripts written in the project (`sbatch`); request only authorized resources; time limits → checkpoint and resubmit; data on shared filesystems is slow for many small files (pack into shards); modules/conda environments per cluster docs |
| Google Colab | sessions are ephemeral and time-limited; GPU type varies; persist checkpoints to authorized storage; do not upload private data without authorization |
| Kaggle notebooks | quotas on GPU hours; internet may be disabled; datasets attached as inputs; outputs persisted per version |
| Remote SSH | use terminal multiplexers or job schedulers for long runs; transfer data only with authorization |
| Cloud GPU | the agent never creates, resizes or starts instances; uses only instances the user already provides; mind egress and storage costs |

## Checkpointing and recovery

- Save model, optimizer, scheduler, scaler, epoch/step, RNG states and the config at regular intervals and at the end.
- Write atomically (temporary file then rename); keep the last *k* and the best checkpoint.
- On resume: verify config compatibility; restore RNG states; log the interruption on training curves.
- Prefer `safetensors` for weights; trust only your own pickled checkpoints.

## Adapting experiments to hardware

Scale batch (with accumulation), resolution or sequence length, model size, precision and the number of seeds to the available memory and time budget. Record any scaled-down setting as a deviation from the intended design.

## Rules

Do not provision resources, consume credits or enable cloud services. Ask before long-running jobs.

## Related skills

training-profiling, pytorch-precision-and-backends, distributed-training, reproducibility.

For a compact environment decision guide, see [knowledge/hardware.md](../../../knowledge/hardware.md). Record free and total memory separately, concurrent local inference, actual backend capability, offline restrictions and allocation limits. Use validated profiles only when workload and environment match; otherwise propose a bounded revalidation. Never terminate another process or allocate paid resources without approval.
