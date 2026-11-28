# Training profile — <profile-name> v<version>

Status: **VALIDATED** | **UNVALIDATED** (reason: <…>) | **REVALIDATION REQUIRED**
Declarative twin: `configs/training/<profile-name>.yaml`

## Hardware identity
<GPU model × count, VRAM, compute capability; CPU; RAM; storage type of data>

## Software versions
<OS, Python, PyTorch, CUDA/ROCm build, driver, cuDNN, key libraries>

## Applicable workloads
<model family and size range, input shapes/sequence lengths, precision requirement>

## Model characteristics (at validation time)
<architecture, parameter count>

## Dataset characteristics (at validation time)
<format, item size, storage location, decode cost>

## Selected settings
| Setting | Value | Reason |
|---|---|---|
| device | | |
| precision / autocast dtype | | |
| grad scaling | | |
| float32 matmul precision / TF32 | | |
| torch.compile (mode, dynamic) | | |
| cudnn.benchmark / deterministic | | |
| memory format | | |
| attention backend | | |
| optimizer implementation (fused/foreach) | | |
| micro-batch / accumulation / effective batch | | |
| gradient checkpointing | | |
| num_workers / pin_memory / persistent_workers / prefetch_factor | | |
| distributed strategy | | |

## Validation evidence
<link to PYTORCH_OPTIMIZATION_REPORT; measured throughput (median, spread), peak memory, stability check; date>

## Known limitations
<…>

## Revalidation conditions
<hardware/software/workload changes that invalidate this profile; throughput tolerance>
