# Strategy: reproducible

**Primary objective.** Run-to-run repeatability on the same hardware and software stack.

**Suitable hardware.** Any; results are not expected to be bitwise identical across different GPUs, drivers or library versions.
**Suitable workloads.** Reproducibility studies, debugging, comparisons of small effects.

**Candidate settings.**
- Seed Python, NumPy and PyTorch on all devices; seed DataLoader workers (`worker_init_fn`) and pass a seeded `generator` to samplers.
- `torch.use_deterministic_algorithms(True)` (use `warn_only=True` while auditing).
- `cudnn.benchmark=False`, `cudnn.deterministic=True`.
- `CUBLAS_WORKSPACE_CONFIG` set before CUDA initialization, as documented by PyTorch.
- Fixed precision mode; no `torch.compile` unless its determinism has been checked for the model.
- Fixed `num_workers` (augmentation randomness may depend on it).

**Compatibility checks.** Some operations raise errors in deterministic mode; identify and replace or accept warn-only with documentation.

**Profiling metrics.** Step time overhead vs. [balanced](balanced.md); repeat-run metric difference.

**Trade-offs.** Slower; some kernels unavailable.

**Scientific implications.** Enables bitwise comparison on one stack; still use multiple seeds for claims about generalization.

**Failure conditions.** Unsupported deterministic ops; repeat runs differ (investigate data order and third-party ops).

**Revalidation conditions.** Any software version or hardware change.
