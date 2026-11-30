# Research environment decisions

Detect actual framework/backend/device support rather than assume a vendor implies availability. Inspect free and total memory, storage and concurrent inference. On CUDA, ROCm, MPS, MLX, XPU, CPU or multi-GPU, use only installed supported APIs; propose a conservative unvalidated configuration if tests are unavailable. For HPC/cloud/Colab, verify allocation and session limits; for offline projects use existing local data and dependencies. Never terminate another process or provision resources without approval.

## Load next, only as needed

- [hardware-environments](../curation/skills/hardware-environments/SKILL.md)
- [training-profiling](../curation/skills/training-profiling/SKILL.md)
- [gpu-memory-optimization](../curation/skills/gpu-memory-optimization/SKILL.md)
- [distributed-training](../curation/skills/distributed-training/SKILL.md)
- [inference-optimization](../curation/skills/inference-optimization/SKILL.md)

External reading starting point: https://pytorch.org/get-started/locally/ (verify installed version and current documentation before using; not a new dependency or verified integration).
