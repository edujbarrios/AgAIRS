---
name: training-profiling
description: Identifies, validates and records a suitable PyTorch training configuration for a given workload and machine through bounded smoke tests and profiling — throughput, step-time breakdown, peak memory, utilization and stability — then stores it as a reusable declarative training profile with revalidation conditions. Use before the first substantial training run on a machine, when hardware or software changes, or when deciding whether an existing profile can be reused.
license: Apache-2.0
metadata:
  family: pytorch-performance
  version: "0.1.0"
---

# Training configuration profiling and reusable profiles

## Activation

New workload class or machine; changed PyTorch/driver/hardware; slow or unstable training suspected to be configuration-related; "optimize PyTorch for my hardware".

## Reuse check (always first)

A profile is reusable when **all** hold: same hardware identity (GPU model/count, CPU class, storage type), compatible software (PyTorch major.minor, CUDA/ROCm, driver class), same workload class (model family and size range, input shape range, precision requirement), comparable available memory and **concurrent resource usage** (e.g. a local inference server on the same GPU), and none of its revalidation conditions is triggered. Full checklist: [compatibility check](../../../profiles/training/README.md#reuse-first-compatibility-check). If reusable: load it, cite it in the experiment config, skip profiling.

Choose the optimization objective first — [balanced, maximum-throughput, minimum-vram, reproducible, low-resource, local-agent-shared-gpu or distributed-training](../../../profiles/training/README.md) — and derive candidates from it. Never apply generic settings blindly.

## Protocol (when no profile applies)

1. **Inspect existing configuration records** (`configs/training/`, `PYTORCH_OPTIMIZATION_REPORT.md`).
2. **Conservative baseline:** FP32 (or BF16 where clearly supported), no compile, modest `num_workers`, `pin_memory` on CUDA, batch size known to fit.
3. **Identify likely bottlenecks:** data-bound vs. compute-bound vs. memory-bound (synthetic-batch comparison; utilization).
4. **Estimate memory** analytically, then confirm with one step.
5. **Select a small candidate set** (typically 3–6 configurations) targeting the bottleneck, e.g. {AMP dtype} × {compile on/off} × {workers 4/8}. Use the PyTorch family skills for candidate options.
6. **Smoke tests** (authorized): each candidate runs N warm-up + M measured steps on real data.
7. **Bounded profiling** (authorized): PyTorch Profiler on a few steps for the best 1–2 candidates.
8. **Compare** on the metrics below.
9. **Verify numerical stability:** loss trajectory over a short run vs. the baseline; no NaN/Inf; GradScaler behavior.
10. **Verify convergence behavior** only where evidence suffices (short runs cannot prove final quality; say so).
11. **Select and document** the best observed configuration as a profile ([template](../../../templates/TRAINING_PROFILE.md)) and a report ([template](../../../templates/PYTORCH_OPTIMIZATION_REPORT.md)).
12. **Reuse** across compatible experiments; register in `STATE.md`.

## Measurements

samples/s, tokens/s, iterations/s, time per step, time per epoch (estimated from steps — label as estimate), peak allocated/reserved GPU memory, GPU utilization (e.g. `nvidia-smi`/`rocm-smi` sampling), CPU utilization, data-loading time, forward / backward / optimizer-step time, compilation overhead, stability indicators, and validation performance where measured.

## Measurement hygiene

- Start every candidate from the **same initial model and optimizer state** (save once, restore before each candidate), the same data subset and order, and the same step count.
- Record concurrent GPU processes during measurement; numbers taken under contention are labelled as such.
- Warm up before timing (cuDNN autotuning, compile, caches).
- Synchronize (`torch.cuda.synchronize()`) or use CUDA events for GPU timing; `torch.utils.benchmark.Timer` handles warm-up/sync for micro-benchmarks.
- Repeat and report median and spread.
- Same data subset, same batch composition, same model for all candidates.
- Profiler usage (illustrative): `torch.profiler.profile(activities=[ProfilerActivity.CPU, ProfilerActivity.CUDA], schedule=torch.profiler.schedule(wait=1, warmup=2, active=3), record_shapes=True, profile_memory=True)`; inspect `key_averages()` or export a trace.

## Budget rules

- Infrastructure optimization gets a **fixed small share** of the budget (record it, e.g. "≤ 5% or ≤ 20 minutes").
- Stop when the bottleneck is removed or gains fall below a threshold (e.g. < 5%).
- A faster configuration is not automatically better research: if it changes numerics (precision, determinism, batch size), confirm comparability.
- Keep throughput tuning **separate** from scientific hyperparameter search.

## Determinism vs. throughput

State the policy chosen and why: reproducibility studies, debugging and small-effect comparisons favor deterministic settings; large exploratory sweeps may favor throughput with more seeds.

## Without profiling capability

Provide a justified conservative recommendation from hardware facts and mark it **UNVALIDATED** in the profile, with the measurements needed to validate it. Never fabricate measurements.

## Profile catalogue

Starting templates for common situations: [references/profile-templates.md](references/profile-templates.md). They are hypotheses to validate, not guarantees.

## Related skills

pytorch-precision-and-backends, pytorch-dataloader-optimization, gpu-memory-optimization, distributed-training, hardware-environments. Protocol: [protocols/pytorch-training-configuration.md](../../../protocols/pytorch-training-configuration.md).
