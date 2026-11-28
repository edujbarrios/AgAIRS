---
name: reproducibility
description: Records and verifies everything needed to reproduce AI experiments — dataset fingerprints, splits and transformations, model identifiers, versions and checkpoint identity, architecture and training parameters, hardware and software versions, random seeds, PyTorch backend and precision settings, optimization profiles, code revisions, notebook execution environment, metric definitions and visualization configuration — and documents sources of nondeterminism. Use for every experiment and whenever reproducing a prior result.
license: Apache-2.0
metadata:
  family: reproducibility
  version: "0.1.0"
---

# Reproducibility

## Activation

Always-on for experiments; explicitly when the user asks to reproduce a result.

## What to record (per experiment)

| Category | Items |
|---|---|
| Data | dataset name, version, fingerprint, split manifest ID, transformations and their parameters, augmentation policy |
| Model | identifier (local path + hash, or hub ID + revision), architecture config, checkpoint hash, tokenizer/processor revision |
| Training | all hyperparameters, effective batch size, steps/epochs, early-stopping rule, training profile name/version |
| Randomness | seeds (Python, NumPy, framework, DataLoader generator), worker count |
| Backend | device, precision/AMP dtype, TF32 setting, `cudnn.benchmark`, deterministic flags, compile mode |
| Software | Python, framework versions, CUDA/ROCm/cuDNN, key library versions (lockfile or `pip freeze` excerpt), Lispyn version if used |
| Hardware | GPU model/count, driver, CPU, RAM |
| Code | git commit (and dirty-state flag), notebook path, command line |
| Evaluation | metric definitions/implementations, evaluation script version, decoding settings |
| Visualization | style config version |

Template: [REPRODUCIBILITY.md](../../../templates/REPRODUCIBILITY.md).

## Sources of nondeterminism (document which apply)

Nondeterministic GPU kernels (atomics in scatter/index ops, some cuDNN algorithms), `cudnn.benchmark` algorithm choice, parallel data loading order and per-worker augmentation, floating-point reduction order across different GPU counts, mixed-precision, library version changes, hardware differences, asynchronous distributed communication.

## Claims

- Do not claim bitwise reproducibility across different hardware or software stacks.
- Distinguish: *bitwise reproducible* (same environment, deterministic settings), *statistically reproducible* (same distribution of results across seeds), *not verified*.

## Reproducing a result

1. Retrieve the stored config, manifests, code revision and environment record.
2. Recreate the environment (lockfile) — installation requires authorization.
3. Verify data fingerprint matches.
4. Re-run with the recorded seed(s); compare metrics with tolerance appropriate to the determinism level.
5. Record the outcome (reproduced / within tolerance / not reproduced, with differences) — a failed reproduction is a result.

## Related skills

experiment-comparison, dataset-splitting-and-versioning, training-profiling, scientific-reporting. Protocol: [protocols/reproducibility.md](../../../protocols/reproducibility.md).
