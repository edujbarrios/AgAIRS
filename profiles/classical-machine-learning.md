# Profile: classical-machine-learning

**Purpose.** Tabular and small-data modeling, clustering and anomaly detection with leakage-safe pipelines.

**Activate when** data are tabular or small, or a strong non-neural baseline is needed.

| | Skills |
|---|---|
| Core | `classical-ml`, `dataset-profiling`, `dataset-splitting-and-versioning`, `model-evaluation`, `statistical-analysis` |
| Optional | `hyperparameter-optimization`, `time-series-research`, `scientific-visualization`, `experiment-comparison`, `dataset-annotation` |

**Protocols.** [model-training §A](../protocols/model-training.md), [hyperparameter-optimization](../protocols/hyperparameter-optimization.md).

**External tools (optional).** scikit-learn; gradient-boosting libraries if installed; Optuna.

**Expected artifacts.** Pipeline definition; cross-validation design; baseline ladder results; calibration and error slices.

**Hardware.** CPU is usually sufficient.

**Datasets.** Preprocessing inside CV folds; group and temporal constraints respected.

**Reproducibility.** CV seeds, fold assignments, library versions.

**Metrics.** Task metrics with CIs; PR-AUC for imbalance; calibration where probabilities matter.

**Security.** Standard data rules.

**Completion.** Best model selected on validation and confirmed once on test, compared with the baseline ladder.
