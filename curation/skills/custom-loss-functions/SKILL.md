---
name: custom-loss-functions
description: "Derive and validate bespoke loss functions, weighting, reductions and numerical behavior; use when changing the objective."
license: Apache-2.0
metadata:
  family: mathematics
  version: "0.1.0"
---

# Custom Loss Functions

## Activation

Derive and validate bespoke loss functions, weighting, reductions and numerical behavior; use when changing the objective.

## Inputs

Task, shapes, target encoding and reference objective. Read project state and inspect reusable utilities before creating new ones.

## Method

1. Write equations with axes, units, masks and reduction; define empty-target behavior.
2. Compare with established losses and hand-computable cases; use stable log-space math where appropriate.
3. Check global reduction and weighting across variable batches, tokens, ranks and accumulation.
4. Test gradients analytically or with finite differences/gradcheck in suitable precision; cover extreme inputs and all-masked cases.
5. Ablate against matched baseline; inspect gradient scale, calibration and metric tradeoffs.

## Outputs

Objective specification, gradient-check plan and ablation report.

## Validation and failure modes

Check sign, broadcast, finite values and reduction. Avoid detached gradients, zero denominators and fitting weights on test. Mark unexecuted checks NOT DONE and unmeasured recommendations UNVALIDATED; measured results must point to actual artifacts.

## Security and reproducibility

Follow the [constitution](../../../CONSTITUTION.md) and [methodology](../../../METHODOLOGY.md). Preserve original data, stay within authorized locations, ask before training, downloads, installs, transfers or resource-consuming runs, and record effective configuration, versions, seeds, split identity, budgets and failures. Reuse validated profiles and shared utilities where appropriate.

## Related skills

[mathematical-reasoning](../mathematical-reasoning/SKILL.md), [neural-architecture-design](../neural-architecture-design/SKILL.md), [training-stability-debugging](../training-stability-debugging/SKILL.md).
