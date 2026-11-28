---
name: distributed-training
description: Plans multi-GPU and multi-node training — DistributedDataParallel, Fully Sharded Data Parallel and ZeRO-style sharding, distributed sampling, gradient synchronization and accumulation, communication overhead, multi-GPU memory management and distributed checkpointing — via torchrun, Accelerate, Lightning or DeepSpeed. Use only when the workload and available hardware justify more than one device.
license: Apache-2.0
metadata:
  family: pytorch-performance
  version: "0.1.0"
---

# Distributed training

## Activation

More than one GPU available **and** (training is too slow on one device **or** the model/batch does not fit). Otherwise, prefer single-device training: it is simpler and easier to reproduce.

## Choosing a strategy

| Situation | Strategy |
|---|---|
| Model fits on one GPU; want speed | DDP (data parallel) |
| Model + optimizer state does not fit | FSDP (PyTorch; the API differs between versions — wrapper class vs. newer `fully_shard` *(check version)*) or DeepSpeed ZeRO stages |
| Very large models | tensor/pipeline parallelism via specialized frameworks — justify carefully |
| Multiple nodes | same strategies + fast interconnect; launcher via SLURM/`torchrun --nnodes` |

High-level wrappers (Accelerate, Lightning, DeepSpeed launcher) are optional; use what the project already uses.

## Method

1. Single-GPU validated profile first (correctness, memory, throughput).
2. Launch with `torchrun --nproc_per_node=<gpus>` (illustrative); initialize the process group with the right backend (`nccl` for NVIDIA/ROCm GPUs, `gloo` for CPU).
3. Data: `DistributedSampler` (call `sampler.set_epoch(epoch)` each epoch) or framework equivalents; decide behavior for the last uneven batch.
4. Effective batch = per-device batch × world size × accumulation steps. If it changes, revisit LR and warmup (linear scaling is a heuristic to validate, not a rule).
5. Gradient accumulation with DDP: use `model.no_sync()` on non-final micro-steps to avoid redundant all-reduces.
6. BatchNorm: consider `SyncBatchNorm` when per-device batches are small.
7. Logging, checkpointing and evaluation on rank 0 (or with proper gathering of metrics across ranks — `all_reduce` sums, not averages of averages).
8. Checkpoints: DDP — save `model.module.state_dict()` from rank 0; FSDP — use distributed checkpoint utilities (`torch.distributed.checkpoint`) or full-state gathering as documented.
9. Measure scaling efficiency: throughput(N GPUs) / (N × throughput(1 GPU)). Communication overhead shows as low efficiency.

## Failure modes

Hangs from ranks taking different code paths (e.g. conditional evaluation on one rank); different random seeds needed per rank for augmentation but identical model initialization; metrics computed on one rank's shard only; forgetting `set_epoch` (same shuffle every epoch).

## Related skills

training-profiling, gpu-memory-optimization, hardware-environments, reproducibility.
