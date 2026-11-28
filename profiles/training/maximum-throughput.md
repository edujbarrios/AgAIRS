# Strategy: maximum-throughput

**Primary objective.** Highest samples or tokens per second for long runs where wall-clock dominates cost.

**Suitable hardware.** Modern GPUs with tensor cores; stable drivers.
**Suitable workloads.** Long training runs with stable input shapes.

**Candidate settings (test, do not assume).**
- Everything in [balanced](balanced.md).
- `torch.compile` with mode `default`, then `max-autotune` if justified; `reduce-overhead` (CUDA graphs) only with static shapes and memory headroom. Inspect graph breaks and recompilations; set `dynamic` appropriately or bucket shapes.
- `cudnn.benchmark=True` for fixed input shapes.
- Channels-last for convolutional models.
- SDPA with Flash or memory-efficient kernels (check which kernel is selected for your dtype, mask and head dimension).
- Larger batch sizes — **this is a scientific change** (optimization dynamics); coordinate learning rate and warmup and record it separately.
- GPU-side augmentation or cached decoded data if input-bound.

**Compatibility checks.** Compile support for the model's ops; shape variability; available headroom for CUDA graphs; kernel availability for the GPU.

**Profiling metrics.** Throughput after warm-up, compilation time, recompilation count, peak reserved memory, GPU utilization.

**Trade-offs.** Long compile times; nondeterminism; higher memory with CUDA graphs; harder debugging.

**Scientific implications.** Faster is not better research: if batch size or precision changes, results are not comparable with earlier runs.

**Failure conditions.** Recompilation storms; graph breaks negating gains; OOM from CUDA graphs; numerical divergence.

**Revalidation conditions.** PyTorch minor version change (compiler behavior changes), shape range change, GPU change.
