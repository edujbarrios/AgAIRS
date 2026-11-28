# Strategy: minimum-vram

**Primary objective.** Fit the model and an adequate effective batch into limited GPU memory.

**Suitable hardware.** GPUs with little memory relative to the model; shared GPUs.
**Suitable workloads.** Large-model fine-tuning; high-resolution vision; long sequences.

**Candidate settings (in approximate order of scientific impact, lowest first).**
1. Fix leaks; `torch.inference_mode()` for evaluation; `zero_grad(set_to_none=True)`.
2. Mixed precision (BF16 where supported).
3. Memory-efficient attention via SDPA.
4. Micro-batch + gradient accumulation to keep the effective batch.
5. Gradient checkpointing (`use_reentrant=False`).
6. Freezing or PEFT (LoRA; QLoRA if the quantization backend supports the platform).
7. Memory-light optimizer states (8-bit, factored) — a scientific change.
8. Allocator configuration for fragmentation (e.g. expandable segments; check the environment variable name for the installed version).
9. CPU offloading — large slowdowns; justify.
10. Sharding across GPUs (see [distributed-training](distributed-training.md)).

**Compatibility checks.** Quantization backend support; checkpointing compatibility with the model; BatchNorm behavior with small micro-batches.

**Profiling metrics.** Peak allocated and reserved memory per configuration; step time overhead of each technique; effective batch size.

**Trade-offs.** Slower steps (checkpointing, offloading); changed optimization (8-bit states, tiny micro-batches with BatchNorm).

**Scientific implications.** Record each technique; techniques that change optimization must be held constant across compared runs.

**Failure conditions.** OOM persists at micro-batch 1; overhead makes the budget infeasible; quality regression from optimizer-state reduction.

**Revalidation conditions.** Model size, sequence length or resolution change; concurrent GPU usage change; GPU change.
