---
name: custom-optimizers
description: "Designs and validates new or modified optimization update rules — state handling, parameter groups, state-dict save/load, equivalence against standard optimizers on toy problems. Use when implementing a non-standard optimizer or update rule; for choosing and tuning standard optimizers use hyperparameter-optimization."
license: Apache-2.0
metadata:
  family: optimization
  version: "0.1.0"
---

# Custom Optimizers

## Activation

Design and verify novel optimization update rules, state and scheduler interactions; not routine optimizer choice.

## Inputs

Update equations, parameter groups, reference optimizer and precision. Read project state and inspect reusable utilities before creating new ones.

## Method

1. Derive state initialization, step counts, bias correction and decay semantics.
2. Compare individual updates against a simple scalar/quadratic reference.
3. Test serialization, resume, parameter groups, missing gradients and mixed precision; handle sparse gradients only if supported.
4. Profile overhead and memory against standard optimizer; validate fused/distributed support before claiming it.
5. Compare convergence and generalization with equal tuning budgets and recorded seeds.

## Outputs

Update specification, state contract, validation and comparison.

## Validation and failure modes

Check exact reference parameter deltas, finite updates and scheduler after real steps; avoid coupled/decoupled decay confusion. Mark unexecuted checks NOT DONE and unmeasured recommendations UNVALIDATED; measured results must point to actual artifacts.

## Security and reproducibility

Follow the [constitution](../../../CONSTITUTION.md) and [methodology](../../../METHODOLOGY.md). Preserve original data, stay within authorized locations, ask before training, downloads, installs, transfers or resource-consuming runs, and record effective configuration, versions, seeds, split identity, budgets and failures. Reuse validated profiles and shared utilities where appropriate.

## Related skills

[mathematical-reasoning](../mathematical-reasoning/SKILL.md), [training-from-scratch](../training-from-scratch/SKILL.md), [training-stability-debugging](../training-stability-debugging/SKILL.md).
