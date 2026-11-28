---
name: classical-ml
description: Applies classical machine learning — linear and logistic models, tree ensembles and gradient boosting, SVMs, k-NN, clustering, anomaly detection, dimensionality reduction and ensembles — with leakage-safe pipelines and cross-validation, typically via scikit-learn. Use for tabular or small-data problems, as strong baselines before deep learning, or when interpretability and low compute matter.
license: Apache-2.0
metadata:
  family: machine-learning
  version: "0.1.0"
---

# Classical machine learning

## Activation

Tabular data; small datasets; baselines for any supervised task (including on embeddings from a frozen deep model); clustering and anomaly detection.

## Baseline ladder

1. Trivial: majority class / mean / last value (time series).
2. Linear: logistic or ridge regression with standardized features.
3. Tree ensembles: random forest; gradient boosting (scikit-learn `HistGradientBoosting*`, or XGBoost/LightGBM/CatBoost if installed).
4. Only then: neural models, compared against the best of the above.

## Method

1. Build a single `Pipeline`/`ColumnTransformer` (imputation, encoding, scaling, model) so preprocessing is fitted inside each CV fold.
2. Choose CV consistent with the split design (stratified, `GroupKFold`, `TimeSeriesSplit`).
3. Tune with bounded search (randomized or Bayesian); nested CV if reporting tuned CV performance.
4. Evaluate with task-appropriate metrics; calibrate probabilities if they will be used as probabilities.
5. Inspect: permutation importance (on held-out data), partial dependence, error slices.

## Task notes

- **Imbalance:** class weights or threshold tuning on validation; report PR-AUC alongside ROC-AUC.
- **Clustering:** no ground truth → report internal indices (silhouette, Davies–Bouldin) with caution, stability across seeds/subsamples, and qualitative inspection; with labels, ARI/NMI.
- **Anomaly detection:** isolation forest, one-class SVM, LOF, robust covariance; evaluate on labeled anomalies if available; contamination parameter is an assumption — state it.
- **Dimensionality reduction:** PCA for preprocessing; t-SNE/UMAP for visualization only (distances and cluster sizes are not reliable).

## Failure modes

Scaling before splitting; target encoding outside folds; impurity-based feature importance treated as causal; using the test set for threshold selection.

## Related skills

model-evaluation, statistical-analysis, hyperparameter-optimization, dataset-splitting-and-versioning.
