---
name: time-series-research
description: "Guides temporal modeling — forecasting, temporal classification and anomaly detection, temporal splits with gaps, rolling-origin evaluation and scale-free error metrics. Use when time order matters for prediction or leakage."
license: Apache-2.0
metadata:
  family: time-series
  version: "0.1.0"
---

# Time Series Research

## Activation

Design temporal forecasting, classification and anomaly experiments with leakage-aware horizons and splits.

## Inputs

Timestamps, horizon, frequency, groups and objective. Read project state and inspect reusable utilities before creating new ones.

## Method

1. Inspect sampling irregularity, time zones, missing intervals and features available at prediction time.
2. Define chronological rolling/expanding splits, horizon and gap; fit transforms only on training.
3. Compare naive/seasonal and classical baselines before deep temporal models; declare known future covariates.
4. Evaluate by horizon and series using appropriate MAE/RMSE/MASE or quantile metrics; handle zero denominators.
5. Plot chronological predictions, intervals and residuals; assess regime changes and extrapolation.

## Outputs

Temporal split manifest, baseline plan and horizon report.

## Validation and failure modes

Check every feature timestamp against prediction cutoff; avoid random splits, future normalization and teacher-forced evaluation. Mark unexecuted checks NOT DONE and unmeasured recommendations UNVALIDATED; measured results must point to actual artifacts.

## Security and reproducibility

Follow the [constitution](../../../CONSTITUTION.md) and [methodology](../../../METHODOLOGY.md). Preserve original data, stay within authorized locations, ask before training, downloads, installs, transfers or resource-consuming runs, and record effective configuration, versions, seeds, split identity, budgets and failures. Reuse validated profiles and shared utilities where appropriate.

## Related skills

[dataset-splitting-and-versioning](../dataset-splitting-and-versioning/SKILL.md), [classical-ml](../classical-ml/SKILL.md), [model-evaluation](../model-evaluation/SKILL.md).
