# Example: PyTorch performance optimization

> Instructional walkthrough. No real measurements.

**Objective.** Find a training configuration for this machine once, record it, and reuse it for later experiments.

```text
Use the PyTorch performance profile in optimization mode. Find a training
configuration for my GPU and the CNN in src/models. Profiling budget: 20 minutes.
Check whether anything else is using the GPU first. Save the result as a
training profile and reuse it for future CNN experiments.
```

| | |
|---|---|
| Profile · mode | pytorch-performance · optimization |
| Skills | `hardware-environments`, `training-profiling`, `pytorch-precision-and-backends`, `pytorch-dataloader-optimization`, `gpu-memory-optimization` |
| Permissions | short profiling runs within 20 minutes; write configs and reports |

**Stages.** Reuse check against existing profiles ([compatibility table](../profiles/training/README.md#reuse-first-compatibility-check)) → inspect hardware, versions and concurrent GPU processes → choose an objective (e.g. [balanced](../profiles/training/balanced.md)) → conservative baseline → bottleneck classification (real vs. synthetic batch) → 3–6 candidates supported by the hardware → each from the same saved model/optimizer state and data order → measure after warm-up → stability check vs. FP32 → record all candidates and the selected profile.

**Artifacts.** `PYTORCH_OPTIMIZATION_REPORT.md`, `configs/training/<name>.yaml` (status `validated` for throughput and stability, "convergence not assessed"), `STATE.md` entry.

**Resources.** The profiling budget is fixed; `torch.compile` time counts.

**Validation criteria.** Median of repeated measurements; synchronization before timing; unsupported options recorded as incompatible.

**Failure modes.** Enabling BF16 without checking support; maximizing workers blindly; measuring while a local model server is busy without recording it.

**Follow-up prompts.**

```text
Train the next CNN experiment with the recorded profile.
PyTorch was upgraded — revalidate only what the upgrade affects.
```
