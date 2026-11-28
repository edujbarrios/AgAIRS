# Strategy: balanced

**Primary objective.** Reasonable throughput with minimal numerical and reproducibility side effects. Default starting point.

**Suitable hardware.** Any single GPU; CPU with care.
**Suitable workloads.** Most single-device training and fine-tuning.

**Candidate settings (test, do not assume).**
- AMP with BF16 where `torch.cuda.is_bf16_supported()` is true; otherwise FP16 with `torch.amp.GradScaler`; FP32 on CPU unless BF16 CPU support is confirmed.
- TF32 matmul on GPUs that support it (`torch.set_float32_matmul_precision("high")` or version-specific settings).
- `pin_memory=True` with `non_blocking=True` transfers; a small worker grid (e.g. 2/4/8) chosen by measurement; `persistent_workers=True` when `num_workers > 0`.
- Fused or foreach optimizer implementation where available.
- No `torch.compile` initially; test it later only if the run is long enough to amortize compilation.

**Compatibility checks.** Precision support per device; installed PyTorch version exposes the chosen APIs; DataLoader start method (spawn on Windows/macOS).

**Profiling metrics.** Step time, samples/s, peak memory, data-loading share, loss trajectory vs. FP32 reference.

**Trade-offs.** Mixed precision changes numerics slightly; nondeterministic kernels may remain.

**Scientific implications.** Runs compared against FP32 results are not numerically identical; keep the same profile across compared experiments.

**Failure conditions.** NaN/Inf or repeated scaler skips; data-loading share above compute; OOM.

**Revalidation conditions.** Any change in the [compatibility table](README.md#reuse-first-compatibility-check).
