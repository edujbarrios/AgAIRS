---
name: out-of-distribution-detection
description: "Evaluate detection of out-of-distribution inputs and robustness to domain shift; use when distinguishing in-distribution from shifted inputs is central."
license: Apache-2.0
metadata:
  family: evaluation
  version: "0.1.0"
---

# out-of-distribution-detection

## Activation

Evaluate detection of out-of-distribution inputs and robustness to domain shift; use when distinguishing in-distribution from shifted inputs is central.

## Method

1. Define in-distribution population, realistic shift types and operational costs; separate threshold-selection shifts from final evaluation shifts.
2. Establish baseline scores such as confidence, energy or distance as applicable; fit score parameters only on authorized training/validation data.
3. Compare detection metrics AUROC, AUPR with positive class specified, FPR at stated TPR and threshold-dependent errors; include class imbalance.
4. Measure in-distribution accuracy and calibration alongside OOD detection, with near/far shifts and subgroup analysis.
5. Report threshold policy, shift provenance and limitations; do not claim guarantees on unseen distributions.

## Outputs and validation

Shift manifest, score/threshold specification and evaluation. Avoid selecting thresholds on final shifts or conflating OOD with misclassification. Mark unexecuted checks NOT DONE and estimates UNVALIDATED; cite actual project artifacts for measured claims.

## Boundaries

Follow the canonical constitution and project permissions. Preserve original data, record effective configuration, versions and evidence, and obtain authorization before resource-consuming execution or transfers. Resolve the following links from the canonical checkout.

## Related skills

[model-uncertainty](../model-uncertainty/SKILL.md), [model-evaluation](../model-evaluation/SKILL.md), [dataset-splitting-and-versioning](../dataset-splitting-and-versioning/SKILL.md).
