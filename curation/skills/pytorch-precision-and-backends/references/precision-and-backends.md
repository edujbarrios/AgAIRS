# Precision and backend reference

APIs change across PyTorch releases. Always confirm against the documentation for the **installed** version. Items marked *(check version)* have changed recently or vary by release.

## Hardware support summary (general guidance — verify per device)

| Hardware | FP16 | BF16 | TF32 | Notes |
|---|---|---|---|---|
| NVIDIA Volta/Turing (CC 7.x) | tensor cores | not native (may be emulated/slow) | no | use FP16 + GradScaler |
| NVIDIA Ampere and newer (CC ≥ 8.0) | yes | yes | yes | BF16 autocast is a common candidate |
| NVIDIA Hopper and newer | yes | yes | yes | FP8 via specialized libraries — outside standard autocast |
| AMD Instinct (ROCm) | yes | MI200 and newer generally | n/a | device type is `cuda` in ROCm builds; check ROCm/PyTorch compatibility matrix |
| Apple Silicon (MPS) | yes | depends on OS/PyTorch version *(check version)* | n/a | some ops fall back to CPU; set `PYTORCH_ENABLE_MPS_FALLBACK=1` only knowingly |
| CPU (x86/ARM) | limited | BF16 on CPUs with suitable instructions | n/a | `torch.autocast("cpu", dtype=torch.bfloat16)` |
| Intel GPU (XPU) | yes | yes | — | `torch.xpu` in recent PyTorch *(check version)* |

Check programmatically: `torch.cuda.get_device_capability()`, `torch.cuda.is_bf16_supported()`.

## Current vs. deprecated APIs

| Purpose | Prefer | Avoid (deprecated) |
|---|---|---|
| Autocast | `torch.autocast(device_type=..., dtype=...)` or `torch.amp.autocast(...)` | `torch.cuda.amp.autocast` |
| Gradient scaler | `torch.amp.GradScaler("cuda")` | `torch.cuda.amp.GradScaler` |
| SDPA backend selection | `torch.nn.attention.sdpa_kernel([SDPBackend.FLASH_ATTENTION, ...])` | `torch.backends.cuda.sdp_kernel` |
| TF32 control | `torch.set_float32_matmul_precision("high")`; recent releases add per-backend `fp32_precision` settings *(check version)* | mixing old `allow_tf32` flags with new settings |
| Checkpointing | `torch.utils.checkpoint.checkpoint(fn, *args, use_reentrant=False)` | implicit reentrant default |
| Loading checkpoints | `torch.load(path, weights_only=True)` (default in recent releases) or safetensors | unrestricted pickle loading of untrusted files |

## `torch.compile`

- Modes: `"default"`, `"reduce-overhead"` (CUDA graphs), `"max-autotune"`, `"max-autotune-no-cudagraphs"`.
- `dynamic=None` (default: recompile then generalize), `True`, `False`. Many distinct shapes → recompilations; pad/bucket inputs or mark dynamic.
- Inspect graph breaks: `torch._dynamo.explain(model)(example_input)` or the `TORCH_LOGS` environment variable (e.g. `graph_breaks`, `recompiles`).
- First iterations include compilation; exclude them from throughput, but count them in the budget.
- Compile the model (or the train step) once; avoid recompiling per epoch.

## Autocast behavior

Autocast runs matmuls/convs in the low-precision dtype and keeps precision-sensitive ops (softmax, norms, losses, reductions) in FP32 per op lists. Code outside the autocast region runs in the tensor's dtype. Do not call `.half()` on the whole model for training with autocast.

## GradScaler loop (FP16)

```python
scaler = torch.amp.GradScaler("cuda")
with torch.autocast("cuda", dtype=torch.float16):
    loss = compute_loss(batch)
scaler.scale(loss).backward()
scaler.unscale_(optimizer)
torch.nn.utils.clip_grad_norm_(model.parameters(), max_norm)
scaler.step(optimizer)
scaler.update()
optimizer.zero_grad(set_to_none=True)
```

## Determinism checklist

- Seed Python, NumPy, PyTorch (all devices); seed DataLoader workers and pass a `generator`.
- `torch.use_deterministic_algorithms(True)` (optionally `warn_only=True` while auditing).
- `torch.backends.cudnn.benchmark = False`; `torch.backends.cudnn.deterministic = True`.
- `CUBLAS_WORKSPACE_CONFIG=:4096:8` (or `:16:8`) set **before** CUDA initialization, per PyTorch reproducibility docs.
- Bitwise reproducibility is not expected across different GPUs, drivers, CUDA/cuDNN or PyTorch versions.

## Attention kernels

SDPA picks a kernel based on device, dtype (Flash typically requires FP16/BF16), head dimension, mask type and dropout. Arbitrary dense masks may force a slower kernel; prefer `is_causal=True` for causal masking. External Flash-Attention packages require matching CUDA/PyTorch builds — treat installation as a dependency decision requiring authorization.
