---
name: model-debugging
description: "Isolate implementation, shape, masking, state, preprocessing and inference correctness bugs using minimal fixtures and differential checks. Use for incorrect model behavior; training-stability-debugging handles divergence and convergence."
license: Apache-2.0
metadata:
  family: deep-learning
  version: "0.1.0"
---

# model-debugging

## Activation

Isolate implementation, shape, masking, state, preprocessing and inference correctness bugs using minimal fixtures and differential checks. Use for incorrect model behavior; training-stability-debugging handles divergence and convergence.

## Method

1. Reproduce a specific failure with smallest authorized input; record mode, seed, versions and expected versus actual output.
2. Trace input preprocessing, tensor shapes, dtype/device, masks, normalization, train/eval state and output postprocessing.
3. Compare against a simple reference, known invariant or prior working revision; isolate one component at a time using hooks or controlled tests.
4. Check gradients and parameter updates if relevant; preserve failing evidence and avoid broad rewrites before identifying the cause.
5. Fix only the confirmed issue, run targeted regression checks when authorized and record remaining uncertainty.

## Outputs and validation

Minimal reproduction, root-cause hypothesis, regression evidence. Distinguish confirmed bugs from suspected causes; no fabricated passing tests. Mark unexecuted checks NOT DONE and estimates UNVALIDATED; cite actual project artifacts for measured claims.

## Boundaries

Follow the canonical constitution and project permissions. Preserve original data, record effective configuration, versions and evidence, and obtain authorization before resource-consuming execution or transfers. Resolve the following links from the canonical checkout.

## Related skills

[neural-architecture-design](../neural-architecture-design/SKILL.md), [training-stability-debugging](../training-stability-debugging/SKILL.md), [model-inspection](../model-inspection/SKILL.md).
