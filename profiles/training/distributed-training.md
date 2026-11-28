# Strategy: distributed-training

**Primary objective.** Use several GPUs or nodes for speed (data parallel) or capacity (sharding).

**Suitable hardware.** Multi-GPU nodes; clusters with fast interconnect.
**Suitable workloads.** Runs too slow on one device, or models that do not fit one device. Otherwise prefer single-device training.

**Candidate settings.**
- DDP launched with `torchrun`; `DistributedSampler` with `set_epoch` each epoch; `no_sync()` on non-final accumulation micro-steps.
- FSDP (wrapper class or newer `fully_shard` API depending on the installed version) or DeepSpeed ZeRO for memory; distributed checkpoint utilities for sharded state.
- `SyncBatchNorm` when per-device batches are small.
- Logging and checkpointing on rank 0; metrics reduced correctly across ranks.

**Compatibility checks.** Backend (`nccl` for GPUs, `gloo` for CPU); identical code paths on all ranks; interconnect bandwidth; framework versions consistent across nodes.

**Profiling metrics.** Scaling efficiency = throughput(N) / (N × throughput(1)); communication time share; per-rank peak memory.

**Trade-offs.** Complexity; harder reproducibility; effective batch grows with world size.

**Scientific implications.** Effective batch changes optimization; validate LR/warmup changes rather than applying linear scaling blindly.

**Failure conditions.** Hangs from divergent code paths; low scaling efficiency; metrics computed on one rank's shard.

**Revalidation conditions.** World size, interconnect, framework version or sharding strategy changes.

See [distributed-training skill](../../curation/skills/distributed-training/SKILL.md).
