---
name: scientific-machine-learning
description: "Guides machine learning on scientific data — surrogate models, operator learning, units and coordinate systems, scientific array formats and extrapolation assessment. Use for scientific or engineering datasets; when governing equations are imposed in the loss, also use physics-informed-networks."
license: Apache-2.0
metadata:
  family: scientific-ml
  version: "0.1.0"
---

# Scientific Machine Learning

## Activation

Design scientific data models and simulation surrogates with physical units, uncertainty and extrapolation checks.

## Inputs

Domain question, units/equations, measurement or simulation provenance and tolerance. Read project state and inspect reusable utilities before creating new ones.

## Method

1. Document units, coordinates, boundary regimes, uncertainty and discretization; consult domain references.
2. Split independent scenarios/specimens, not correlated points; separate interpolation from extrapolation.
3. Compare physical/numerical or statistical baselines and define domain error and conserved quantities.
4. Validate numerical stability, meaningful limits, trusted reference solutions and resolution sensitivity.
5. Report error/compute tradeoffs, constraint violations and out-of-domain failures.

## Outputs

Domain assumptions, baseline contract and uncertainty report.

## Validation and failure modes

Check units and independent scenarios; avoid treating simulation leakage or aggregate MSE as scientific validity. Mark unexecuted checks NOT DONE and unmeasured recommendations UNVALIDATED; measured results must point to actual artifacts.

## Security and reproducibility

Follow the [constitution](../../../CONSTITUTION.md) and [methodology](../../../METHODOLOGY.md). Preserve original data, stay within authorized locations, ask before training, downloads, installs, transfers or resource-consuming runs, and record effective configuration, versions, seeds, split identity, budgets and failures. Reuse validated profiles and shared utilities where appropriate.

## Related skills

[mathematical-reasoning](../mathematical-reasoning/SKILL.md), [physics-informed-networks](../physics-informed-networks/SKILL.md), [statistical-analysis](../statistical-analysis/SKILL.md).
