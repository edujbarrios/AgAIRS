# Profile: time-series-research

**Purpose.** Forecasting, temporal classification, anomaly detection and sequence modeling.

**Activate when** order in time matters for the prediction or for leakage.

| | Skills |
|---|---|
| Core | `time-series-research`, `dataset-splitting-and-versioning`, `classical-ml`, `model-evaluation`, `statistical-analysis` |
| Optional | `neural-architecture-design`, `training-from-scratch`, `hyperparameter-optimization`, `scientific-visualization`, `training-curves` |

**Protocols.** [model-training](../protocols/model-training.md), [evaluation-ablation-and-comparison](../protocols/evaluation-ablation-and-comparison.md).

**External tools (optional).** pandas, scikit-learn, statistical forecasting libraries if installed; optional Lispyn temporal split macros (see [integrations/lispyn.md](../integrations/lispyn.md)).

**Expected artifacts.** Temporal split design with gap; seasonal-naive and classical baselines; rolling-origin evaluation.

**Hardware.** Usually modest.

**Datasets.** Train on the past, evaluate on the future; features must not use future information; record timezone and frequency.

**Reproducibility.** Cutoff dates, horizon, window lengths.

**Metrics.** MASE, sMAPE, CRPS for probabilistic forecasts, per-horizon error.

**Security.** Standard data rules.

**Completion.** Model compared with seasonal-naive and classical baselines over rolling origins.
