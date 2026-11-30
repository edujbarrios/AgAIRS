---
name: model-uncertainty
description: "Estimate and evaluate predictive uncertainty, calibration and selective prediction; use when confidence reliability is a research objective."
license: Apache-2.0
metadata:
  family: evaluation
  version: "0.1.0"
---

# model-uncertainty

## Activation

Estimate and evaluate predictive uncertainty, calibration and selective prediction; use when confidence reliability is a research objective.

## Method

1. Define uncertainty target (predictive, epistemic or aleatoric where meaningful), task and decision cost; reserve calibration data separate from final test.
2. Establish accuracy and probability baselines; compare appropriate calibration methods, ensembles, stochastic inference or prediction intervals within budget.
3. Measure proper scoring rules (NLL/Brier where applicable), reliability diagrams and calibration error with binning stated; for intervals report coverage and width.
4. Evaluate selective risk versus coverage and relevant subgroups or distribution shifts; quantify variability with appropriate resampling.
5. Document uncertainty assumptions, failure cases and abstention thresholds selected on validation. Do not interpret model confidence as proof.

## Outputs and validation

Calibration protocol, reliability/coverage curves and uncertainty report. Check independent calibration/test splits and metric definitions. Mark unexecuted checks NOT DONE and estimates UNVALIDATED; cite actual project artifacts for measured claims.

## Boundaries

Follow the canonical constitution and project permissions. Preserve original data, record effective configuration, versions and evidence, and obtain authorization before resource-consuming execution or transfers. Resolve the following links from the canonical checkout.

## Related skills

[model-evaluation](../model-evaluation/SKILL.md), [statistical-analysis](../statistical-analysis/SKILL.md), [out-of-distribution-detection](../out-of-distribution-detection/SKILL.md).
