---
name: physics-informed-networks
description: "Guides physics-informed neural networks — PDE residual and boundary losses, collocation sampling, loss balancing and validation against analytical or numerical solutions. Use when a network must satisfy known differential equations."
license: Apache-2.0
metadata:
  family: scientific-ml
  version: "0.1.0"
---

# Physics Informed Networks

## Activation

Design PINNs and physics-constrained objectives with differential residuals, boundary conditions and collocation.

## Inputs

Equation, domain, initial/boundary conditions, units and reference solution. Read project state and inspect reusable utilities before creating new ones.

## Method

1. State PDE/ODE with signs and units; nondimensionalize if useful and define derivative order.
2. Separate interior, boundary/initial and observed points; reserve independent validation grid.
3. Construct residual/condition losses and test derivatives on analytic functions; verify coordinate scaling.
4. Monitor term and gradient scales; consider hard constraints or adaptive collocation where justified.
5. Compare independent solution error, residual, conservation, boundary satisfaction and solver cost.

## Outputs

Equation/loss specification, derivative checks and physical validation.

## Validation and failure modes

Check signs, derivative precision and independent residuals; low residual need not imply correct solution. Mark unexecuted checks NOT DONE and unmeasured recommendations UNVALIDATED; measured results must point to actual artifacts.

## Security and reproducibility

Follow the [constitution](../../../CONSTITUTION.md) and [methodology](../../../METHODOLOGY.md). Preserve original data, stay within authorized locations, ask before training, downloads, installs, transfers or resource-consuming runs, and record effective configuration, versions, seeds, split identity, budgets and failures. Reuse validated profiles and shared utilities where appropriate.

## Related skills

[scientific-machine-learning](../scientific-machine-learning/SKILL.md), [custom-loss-functions](../custom-loss-functions/SKILL.md), [training-stability-debugging](../training-stability-debugging/SKILL.md).
