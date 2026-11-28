# Hardware profile — <machine name>

Inspected: <date> by <agent> · Method: <commands/APIs used> · Unknown items marked "unknown"

## System
- OS / version / architecture: <…>
- Agent environment and permissions: <…>
- Terminal access: <yes/no> · Notebook execution: <yes/no, kernels>
- Network: <available/permitted/restrictions>

## CPU and memory
- CPU model: <…> · Physical / logical cores: <…> · Usable cores (quota/affinity): <…>
- RAM total / available: <…>

## Storage
| Location | Type (SSD/HDD/NAS/removable/remote) | Free space | Notes |
|---|---|---|---|

## Accelerators
| Index | Model | Memory | Compute capability / arch | Driver | Notes |
|---|---|---|---|---|---|
- Interconnect (multi-GPU): <…>

## Software
- Python environments: <…>
- PyTorch: <version>, CUDA build <…> / ROCm <…>, cuDNN <…>, MPS <…>, XPU <…>
- Other frameworks: <TensorFlow, JAX, MLX, …>
- Key libraries: <transformers, peft, trl, accelerate, lightning, scikit-learn, optuna, matplotlib, …>

## Concurrent resource usage
| Process / service | Device | Memory observed (idle / peak if known) | Owner | May be stopped? |
|---|---|---|---|---|
| <e.g. local inference server> | <GPU 0> | <…> | user | no (ask first) |
- Safety margin applied to training: <value and how it was derived>
- Last checked: <date>

## Capabilities summary
- Available: <…>
- Unavailable / unknown: <…>
