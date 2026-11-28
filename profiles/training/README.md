# Training optimization strategies

A **strategy** names a primary optimization objective and the candidate settings worth testing for it. It is not a validated configuration: the consuming agent derives actual values for the project, measures them, and records the result as a project **training profile** ([template](../../templates/TRAINING_PROFILE.md), [declarative example](../../templates/declarative/training-profile.example.yaml)).

| Strategy | Primary objective |
|---|---|
| [balanced](balanced.md) | Good throughput without changing numerics much; the default starting point |
| [maximum-throughput](maximum-throughput.md) | Highest samples or tokens per second for long runs |
| [minimum-vram](minimum-vram.md) | Fit a model or batch into limited GPU memory |
| [reproducible](reproducible.md) | Run-to-run repeatability on the same stack |
| [low-resource](low-resource.md) | CPU-only, small GPU or laptop environments |
| [local-agent-shared-gpu](local-agent-shared-gpu.md) | Training while a local inference server uses the same GPU |
| [distributed-training](distributed-training.md) | Multiple GPUs or nodes |

Detailed candidate lists per hardware family: [training-profiling references](../../curation/skills/training-profiling/references/profile-templates.md). Procedure: [pytorch-training-configuration protocol](../../protocols/pytorch-training-configuration.md).

## Reuse first: compatibility check

A recorded profile may be reused only if **all** of these match its recorded values (or fall inside its stated ranges):

| Dimension | Check |
|---|---|
| GPU identity | model name and memory size |
| GPU count | and interconnect for multi-GPU |
| Driver | major version class |
| PyTorch version | major.minor; build (CUDA/ROCm/CPU) |
| Accelerator backend | CUDA, ROCm, MPS, XPU, CPU |
| Model family | e.g. CNN, decoder-only transformer, VLM |
| Model size | within ~2× of the profiled parameter count |
| Input shape range | resolution or sequence length range |
| Precision | requirement unchanged (e.g. FP32 required vs. mixed allowed) |
| Dataset characteristics | format, storage location/type, decode cost |
| Available memory | free VRAM and RAM comparable to profiling time |
| Concurrent resource usage | other processes on the GPU (e.g. a local model server) comparable |

Any mismatch → mark the profile `revalidation-required` for this workload and re-measure only what the mismatch affects.

## Comparison rules (when profiling is authorized)

- **Bounded budget** recorded in advance (e.g. ≤ 20 minutes or ≤ 5% of the research budget).
- **Same starting state:** each candidate starts from the same initial model weights and optimizer state (save once, restore before each candidate), the same data subset and order (fixed seed and sampler), and the same number of steps.
- **Measure after warm-up**, synchronize before timing, repeat and report median and spread.
- **Metrics:** samples/s, tokens/s, time per optimizer step, time per epoch (estimated from steps — label it), peak allocated and peak reserved memory, data-loading time, GPU and CPU utilization, compilation overhead, numerical stability (NaN/Inf, scaler skips, loss trajectory vs. reference), validation performance only where meaningful.
- **Separate from hyperparameter search.** Throughput profiling fixes *how* the computation runs; hyperparameter search ([hyperparameter-optimization](../../curation/skills/hyperparameter-optimization/SKILL.md)) then runs on top of the frozen profile.
- **Short runs prove throughput, not convergence or generalization.** Say so in the report.
- **No execution, no validation:** if profiling is unavailable or unauthorized, the profile status is `UNVALIDATED`.
