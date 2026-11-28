# Training profile templates (UNVALIDATED starting points)

Each template lists **candidate** settings to test on real hardware. None carries a performance guarantee. Copy into the research project as `configs/training/<name>.yaml` (see [declarative example](../../../../templates/declarative/training-profile.example.yaml)), adapt, validate, and update `validation.status`.

| Profile | Typical situation | Candidate settings to test | Watch out for |
|---|---|---|---|
| `cpu-baseline` | No accelerator; small models; debugging | FP32; `torch.set_num_threads` = physical cores available; `num_workers` small (0–4); BF16 autocast only if CPU supports it | thread oversubscription between DataLoader workers and intra-op threads |
| `nvidia-cuda` | Single NVIDIA GPU, general | AMP (BF16 on CC≥8.0, else FP16+GradScaler); TF32 matmul on CC≥8.0; `pin_memory`; `cudnn.benchmark` for fixed shapes; fused AdamW | variable shapes with benchmark; compile overhead |
| `nvidia-low-vram` | ≤ 12 GB or large model | AMP; micro-batch + gradient accumulation; gradient checkpointing; SDPA memory-efficient kernels; LoRA/QLoRA for large models; 8-bit optimizer as a scientific change | BatchNorm with tiny micro-batches; recomputation slowdown |
| `nvidia-high-throughput` | Long runs where speed matters | `torch.compile` (default, then `max-autotune` if justified); channels-last for CNNs; persistent workers; larger batch with LR rescaling validated | nondeterminism; long compile; recompilation on shape changes |
| `nvidia-reproducible` | Reproducibility studies, debugging | FP32 or fixed AMP dtype; deterministic algorithms; `cudnn.benchmark=False`; `CUBLAS_WORKSPACE_CONFIG`; seeded workers | slower; some ops unsupported in deterministic mode |
| `amd-rocm` | AMD Instinct/Radeon with ROCm PyTorch | device `cuda`; BF16 if supported by the GPU; check MIOpen behavior (autotuning databases) and which SDPA backends are available | version compatibility matrix; kernels differing from CUDA |
| `apple-mps` | Apple Silicon | device `mps`; FP32 baseline; FP16/BF16 autocast only if the installed version supports it on MPS; `num_workers` modest; unified memory shared with system | unsupported ops falling back to CPU; no CUDA-specific flags |
| `multi-gpu` | Several GPUs on one node | DDP via `torchrun`; `DistributedSampler` with `set_epoch`; per-GPU batch × GPUs × accumulation = effective batch; bucket size tuning | LR scaling; logging only on rank 0; uneven last batch |
| `mixed-precision` | Generic AMP layer for other profiles | BF16 preferred where supported; FP16 + scaler otherwise; FP32 for loss and norms (autocast default) | overflow (FP16); comparability with FP32 runs |
| `deterministic` | Generic determinism layer | see `nvidia-reproducible`; CPU: set threads and seeds | cross-hardware non-reproducibility remains |
| `memory-efficient` | Generic memory layer | accumulation, checkpointing, SDPA, set-to-none grads, inference_mode for eval | compute overhead |
| `llm-fine-tuning` | Causal LM SFT/LoRA | BF16 where supported; gradient checkpointing; packing or length bucketing; SDPA/Flash attention; LoRA r/alpha from fine-tuning skill; fused optimizer | padding waste; long-sequence activation memory; tokenizer template |
| `vlm-fine-tuning` | Image-text model | frozen vision encoder; BF16; checkpointing; visual token count controls memory; small micro-batch with accumulation | image preprocessing CPU cost; chat template |
| `cnn-training` | Convolutional vision models | AMP; channels-last; `cudnn.benchmark` with fixed input size; DALI/GPU augmentation if decode-bound; SGD-momentum or AdamW tuned | decode bottleneck; BatchNorm with small batches |

## Revalidation triggers (all profiles)

GPU model or count changes; driver, CUDA/ROCm or PyTorch minor version changes; model size changes by more than ~2× or architecture family changes; input resolution or sequence length range changes; dataset storage moves (e.g. SSD → NAS); precision requirements change; observed throughput differs from the recorded value by more than an agreed tolerance.
