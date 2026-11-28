---
name: pytorch-precision-and-backends
description: Selects and validates PyTorch device, numerical precision and backend settings for a specific machine — FP32, TF32, BF16, FP16, autocast and gradient scaling, float32 matmul precision, torch.compile modes and graph breaks, cuDNN benchmarking, deterministic algorithms, channels-last, scaled dot-product attention and Flash/efficient attention backends, and fused optimizers. Use when configuring or changing how a PyTorch training job runs on CPU, CUDA, ROCm, MPS or XPU.
license: Apache-2.0
metadata:
  family: pytorch-performance
  version: "0.1.0"
---

# PyTorch precision and backend configuration

## Activation

Configuring a new training job; new hardware or PyTorch version; questions about AMP, TF32, BF16, `torch.compile`, cuDNN, attention kernels or determinism.

## Preconditions

1. Read the project's `HARDWARE_PROFILE.md` and existing training profiles. **If a validated profile matches** (hardware, PyTorch/CUDA/ROCm versions, workload class), reuse it and stop here.
2. Know the installed versions: `torch.__version__`, `torch.version.cuda` / `torch.version.hip`, cuDNN version, device names and compute capability.
3. Check API availability in the installed version before using it; avoid deprecated options (see [references/precision-and-backends.md](references/precision-and-backends.md)).

## Decision procedure

1. **Device:** CUDA/ROCm (`torch.cuda.is_available()` — ROCm builds also use the `cuda` device type), MPS (`torch.backends.mps.is_available()`), XPU (`torch.xpu.is_available()` where provided), else CPU. Record the choice.
2. **Precision candidates:**
   - Baseline: FP32 (always valid; use for debugging and as a reference).
   - TF32 matmul/conv: NVIDIA Ampere or newer; changes numerics slightly; enable via `torch.set_float32_matmul_precision("high")` (or the version-specific precision settings).
   - BF16 autocast: only if supported (`torch.cuda.is_bf16_supported()`; natively on Ampere+ NVIDIA, supported AMD Instinct parts; CPU/MPS support depends on version and hardware). Usually no gradient scaling needed.
   - FP16 autocast: wide support on CUDA GPUs; requires `torch.amp.GradScaler`; overflow risk.
   - Mixed precision is a **candidate to measure**, not a default: small models or CPU-bound pipelines may see no benefit.
3. **Backend options (candidates):**
   - `torch.backends.cudnn.benchmark = True` for fixed input shapes (hurts with highly variable shapes; conflicts with determinism).
   - Channels-last for convolutional models on GPUs with tensor cores (`model.to(memory_format=torch.channels_last)` and inputs likewise).
   - `F.scaled_dot_product_attention` for attention; it dispatches to Flash/memory-efficient/math kernels depending on dtype, shapes, masks and hardware. Constrain or inspect backends with `torch.nn.attention.sdpa_kernel` in recent versions.
   - Fused or foreach optimizer implementations (e.g. `AdamW(..., fused=True)` on supported devices).
   - `torch.compile` with mode `default` first; `reduce-overhead` (CUDA graphs; needs static shapes and care with memory) and `max-autotune` (long compile) only when measured beneficial. Check graph breaks; set `dynamic` appropriately for variable shapes. Count compilation time in the budget.
4. **Determinism policy** (choose by research objective):
   - *Reproducible*: fixed seeds, `torch.use_deterministic_algorithms(True)`, `cudnn.benchmark=False`, `CUBLAS_WORKSPACE_CONFIG` set as documented, deterministic DataLoader seeding. Slower; some ops raise errors.
   - *Throughput*: allow nondeterministic kernels; record that runs are not bitwise reproducible; use multiple seeds for claims.
5. **Measure** candidate combinations with [training-profiling](../training-profiling/SKILL.md). Incompatible combinations are common (e.g. `reduce-overhead` with dynamic shapes; deterministic mode with some fused kernels) — test, do not assume.
6. **Record** the selected settings, evidence and revalidation conditions in a training profile ([template](../../../templates/TRAINING_PROFILE.md)).

## Illustrative configuration block (generated in the research project)

```python
# Settings selected by profile "cuda-bf16-ampere" (validated: see configs/training/...)
torch.set_float32_matmul_precision("high")
torch.backends.cudnn.benchmark = True
use_amp, amp_dtype = True, torch.bfloat16
model = model.to(device, memory_format=torch.channels_last)
optimizer = torch.optim.AdamW(model.parameters(), lr=cfg.lr, weight_decay=cfg.wd, fused=True)
with torch.autocast(device_type="cuda", dtype=amp_dtype, enabled=use_amp):
    loss = criterion(model(x), y)
```

Keep these settings in **one** device/config utility, not repeated per notebook.

## Validation

- Loss curves of the optimized configuration match the FP32 reference within noise over a short run.
- No increase in NaN/Inf or GradScaler skipped steps beyond the first iterations.
- Throughput and peak memory measured, not assumed.

## Failure modes

Enabling BF16 on unsupported hardware (silent emulation or errors); forgetting `scaler.unscale_` before clipping in FP16; `cudnn.benchmark` with variable shapes; using deprecated `torch.cuda.amp.*` APIs; attributing a quality change to the model when precision changed too.

## Related skills

training-profiling, gpu-memory-optimization, pytorch-dataloader-optimization, hardware-environments, reproducibility.
