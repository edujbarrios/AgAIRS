# Profile: pytorch-performance

**Purpose.** Find, validate, record and reuse hardware-appropriate PyTorch training configurations.

**Activate when** the user asks to optimize training on their hardware, training is slow or out of memory, or a new machine or PyTorch version is in use.

| | Skills |
|---|---|
| Core | `hardware-environments`, `training-profiling`, `pytorch-precision-and-backends`, `pytorch-dataloader-optimization`, `gpu-memory-optimization` |
| Optional | `distributed-training`, `checkpoint-and-resume`, `training-stability-debugging`, `model-compression`, `model-export-and-inference`, `benchmarking-and-ablation` |

**Protocols.** [pytorch-training-configuration](../protocols/pytorch-training-configuration.md).

**Optimization strategies.** [profiles/training/](training/README.md): balanced, maximum-throughput, minimum-vram, reproducible, low-resource, local-agent-shared-gpu, distributed-training.

**External tools (optional).** PyTorch Profiler, `torch.utils.benchmark`, `nvidia-smi` / `rocm-smi`.

**Expected artifacts.** `HARDWARE_PROFILE.md`; `PYTORCH_OPTIMIZATION_REPORT.md` listing all candidates; training profile with status `validated` or `UNVALIDATED`.

**Hardware.** Inspect concurrent GPU usage (including local inference servers) before measuring.

**Datasets.** Profile on real data with a fixed subset; storage type affects DataLoader settings.

**Reproducibility.** Record determinism policy; compare candidates from identical initial model and optimizer state.

**Metrics.** Samples or tokens per second, time per optimizer step, peak allocated and reserved memory, data-loading time, utilization, compilation overhead, stability.

**Security.** No installation of kernels or extensions without authorization.

**Completion.** A profile is recorded with evidence and revalidation conditions and is referenced by later experiments. Throughput results never claim convergence or generalization.
