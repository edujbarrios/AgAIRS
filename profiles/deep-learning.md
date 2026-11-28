# Profile: deep-learning

**Purpose.** General neural-network research: designing, training and debugging networks on any modality.

**Activate when** the task involves training a neural network and no domain profile fits better.

| | Skills |
|---|---|
| Core | `neural-architecture-design`, `training-from-scratch`, `training-stability-debugging`, `training-profiling`, `training-curves`, `model-evaluation`, `reusable-research-code` |
| Optional | `mathematical-reasoning`, `custom-loss-functions`, `custom-optimizers`, `fine-tuning`, `gpu-memory-optimization`, `pytorch-precision-and-backends`, `checkpoint-and-resume`, `experiment-tracking`, `hyperparameter-optimization`, `statistical-analysis` |

**Protocols.** [architecture-design-and-search](../protocols/architecture-design-and-search.md), [model-training](../protocols/model-training.md), [pytorch-training-configuration](../protocols/pytorch-training-configuration.md).

**External tools (optional).** PyTorch; Lightning or Accelerate if already used; Matplotlib.

**Expected artifacts.** Architecture validation record; training profile; experiment records and metric histories; curves; evaluation report.

**Hardware.** Validate on tiny batches before full runs; reuse validated training profiles.

**Datasets.** Leakage-safe splits fixed before training; preprocessing fitted on train only.

**Reproducibility.** Seeds, effective batch size, precision, backend flags, code revision.

**Metrics.** Task-dependent; always include a baseline and variability across seeds for claims.

**Security.** Load only trusted checkpoints; prefer safetensors.

**Completion.** Hypothesis evaluated against a baseline at matched budget, with failures recorded.
