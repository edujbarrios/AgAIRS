# Protocol: PyTorch hardware optimization and training configuration profiling

**Purpose.** Find, validate and record a training configuration suited to the real hardware and workload, then reuse it — without consuming the research budget on infrastructure.

**Preconditions.** `HARDWARE_PROFILE.md` current; model and data pipeline pass tiny-batch validation; profiling authorized with an explicit budget.

**Relevant skills.** training-profiling, pytorch-precision-and-backends, pytorch-dataloader-optimization, gpu-memory-optimization, distributed-training, hardware-environments.

**Required inputs.** Workload description (model, input shapes, dataset location/format, precision requirement); determinism policy; profiling budget (e.g. ≤ 20 min or ≤ 5% of total).

## Stages

1. **Reuse check** — search `configs/training/` for a validated profile and apply the [compatibility check](../profiles/training/README.md#reuse-first-compatibility-check); check revalidation triggers. Match → reuse; done.
2. **Inspect** — CPU architecture/cores, RAM, GPU architecture/compute capability/VRAM, CUDA/ROCm/driver, PyTorch, cuDNN, MPS; accelerator capabilities; storage throughput of the data location; dataset loading characteristics; model architecture; input dimensions; precision requirements; **concurrent processes using the GPU or CPU** (e.g. a local inference server — see [local-agent-shared-gpu](../profiles/training/local-agent-shared-gpu.md)).
2a. **Choose the optimization objective** ([strategies](../profiles/training/README.md)) and write it in the report.
3. **Baseline** — conservative configuration (see training-profiling skill); measure.
4. **Bottleneck classification** — data-bound (synthetic batch much faster), compute-bound (high GPU utilization), memory-bound (batch limited / OOM), overhead-bound (many small kernels, low utilization with small models).
5. **Memory estimate** — analytic, then measured peak for one step.
6. **Candidate set** — 3–6 configurations targeting the bottleneck:
   - compute-bound: AMP dtype, TF32, channels-last, fused optimizer, `torch.compile`;
   - overhead-bound: larger batch (scientific change — coordinate), `torch.compile`/CUDA graphs;
   - data-bound: see §DL;
   - memory-bound: see §MEM.
7. **Smoke tests** — warm-up + measured steps per candidate on real data.
8. **Bounded profiling** — PyTorch Profiler on the best 1–2.
9. **Compare** — throughput, step-time breakdown, peak memory, utilization, compile overhead.
10. **Stability** — short loss trajectory vs. FP32 reference; NaN/Inf/scaler events.
11. **Convergence** — only claim if sufficient evidence; otherwise state "throughput validated; convergence not assessed".
12. **Select and record** — profile + [PYTORCH_OPTIMIZATION_REPORT.md](../templates/PYTORCH_OPTIMIZATION_REPORT.md); register in `STATE.md`.

## §DL DataLoader optimization

Measure data vs. compute time; test `num_workers` in a small grid; `pin_memory` + `non_blocking`; `persistent_workers`; `prefetch_factor`; caching decoded data; GPU augmentation; streaming formats. Respect OS start-method limits (spawn on Windows/macOS) and container shared-memory limits. Never maximize workers blindly.

## §MEM GPU memory optimization

Measure allocated vs. reserved peak; locate the failing phase; fix leaks; then mixed precision → memory-efficient attention → micro-batch + accumulation → checkpointing → PEFT → optimizer-state reduction (scientific change) → allocator settings → offloading → sharding.

## Decision criteria

- Adopt a candidate only if it improves the target metric (e.g. throughput) beyond measurement noise **and** passes stability checks.
- If two candidates are within noise, prefer the simpler/more deterministic one.
- Stop when the bottleneck is resolved, gains < agreed threshold, or the profiling budget is spent.

## Expected outputs

Training profile (Markdown + declarative YAML), optimization report with all measured candidates (including rejected ones).

## Validation criteria

All numbers measured with warm-up and synchronization; median of repetitions; environment recorded; unvalidated items labelled.

## Failure handling

Unsupported option errors → record as incompatible and continue; compile failures/graph breaks → fall back to eager and note; OOM during profiling → reduce candidate batch and record.

## Resource considerations

Profiling budget is fixed in advance; compile time counts; avoid profiling on the full dataset.

## Security considerations

No installation of optimized kernels/extensions without authorization; no cloud resources.

## Completion criteria

A profile exists with status `validated` (with evidence) or `unvalidated` (with justification and the measurements needed), and is referenced by subsequent experiment configs.
