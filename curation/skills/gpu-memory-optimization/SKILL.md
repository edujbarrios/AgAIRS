---
name: gpu-memory-optimization
description: Diagnoses and reduces GPU memory usage in training and inference — out-of-memory investigation, allocated versus reserved memory, activation, gradient and optimizer-state memory, effective batch size with gradient accumulation, gradient checkpointing, mixed precision, memory-efficient attention, quantization, allocator configuration and fragmentation, CPU offloading and sharding. Use on CUDA out-of-memory errors or when a model or batch must fit in limited VRAM.
license: Apache-2.0
metadata:
  family: pytorch-performance
  version: "0.1.0"
---

# GPU memory optimization

## Activation

`CUDA out of memory` (or ROCm/MPS equivalents); planning a run on low-VRAM hardware; memory growing over time.

## Understand the budget

| Component | Scales with |
|---|---|
| Weights | parameters × bytes per param |
| Gradients | trainable parameters |
| Optimizer state | trainable parameters × state size (AdamW: two moments) |
| Activations | batch × sequence/spatial size × width × depth (often dominant) |
| Temporary buffers, workspace | kernels, attention implementation |
| Allocator overhead / fragmentation | reserved − allocated |

Formulas: [mathematical-reasoning references](../mathematical-reasoning/references/foundations.md).

## Measure correctly

- `torch.cuda.memory_allocated()` — memory occupied by tensors.
- `torch.cuda.memory_reserved()` — memory held by the caching allocator (≥ allocated). `nvidia-smi` shows reserved plus context, not tensor usage.
- `torch.cuda.max_memory_allocated()` after `torch.cuda.reset_peak_memory_stats()` — peak for one step.
- `torch.cuda.memory_summary()` and memory snapshots (`torch.cuda.memory._record_memory_history` in recent versions *(check version)*) for detailed analysis.

## Systematic OOM investigation

1. Reproduce with the smallest failing setting; note **where** it fails (forward, backward, optimizer step, evaluation, checkpoint save).
2. Measure peak memory at batch sizes 1, 2, 4… to separate fixed (weights/optimizer) from per-sample (activations) cost.
3. Check for leaks: memory rising across steps → tensors kept alive (accumulating `loss` instead of `loss.item()`, storing outputs with graphs, lists of predictions on GPU).
4. Evaluation OOM: missing `torch.no_grad()`/`torch.inference_mode()`; evaluation batch too large.
5. Apply remedies in order of least impact on the science.

## Remedies (approximate order)

1. Fix leaks; use `inference_mode` in evaluation; `optimizer.zero_grad(set_to_none=True)`.
2. Mixed precision (BF16/FP16) if supported — reduces activation memory.
3. Memory-efficient attention (SDPA kernels) for transformers.
4. Smaller micro-batch + **gradient accumulation** to keep the effective batch (account for BatchNorm, which sees only the micro-batch).
5. **Gradient checkpointing** (recomputes activations; ~20–40% more compute is a typical order of magnitude — measure).
6. Freeze parameters or use LoRA/QLoRA ([fine-tuning](../fine-tuning/SKILL.md)).
7. Memory-light optimizers (8-bit optimizer states, factored/Adafactor-style) — they change optimization; treat as a scientific change.
8. Allocator configuration for fragmentation, e.g. `expandable_segments:True` via the PyTorch allocator environment variable *(check version for variable name)*.
9. CPU offloading (optimizer states/params) when justified — large slowdowns.
10. Sharding across GPUs (FSDP/ZeRO) — see [distributed-training](../distributed-training/SKILL.md).

## Recording

Training profile memory section: micro-batch, accumulation steps, effective batch, peak allocated/reserved, techniques enabled, measured overhead.

## Failure modes

Reducing batch size without adjusting LR/accumulation (changes the experiment silently); reading `nvidia-smi` as tensor usage; `torch.cuda.empty_cache()` used as a fix (it releases cached blocks but does not reduce peak needs).

## Related skills

pytorch-precision-and-backends, training-profiling, distributed-training, fine-tuning.
