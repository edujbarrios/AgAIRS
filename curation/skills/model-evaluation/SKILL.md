---
name: model-evaluation
description: Selects and computes evaluation metrics and protocols for trained models — classification, regression, detection, segmentation, retrieval, ranking, LLM, VLM, multimodal and RL evaluation — with calibration, robustness, cross-validation, error analysis, fairness analysis where relevant, and strict separation of training, validation and test usage. Use when defining how a model will be judged or when evaluating results.
license: Apache-2.0
metadata:
  family: evaluation
  version: "0.1.0"
---

# Model evaluation

## Activation

Defining the evaluation contract (before training) or evaluating models (after training).

## Evaluation contract (write before training)

Objective-aligned primary metric; secondary metrics; split(s) used for selection vs. reporting; number of seeds; statistical comparison; decision rule. Template: [EVALUATION_PLAN.md](../../../templates/EVALUATION_PLAN.md).

## Metric guide

| Task | Metrics (choose per objective) | Notes |
|---|---|---|
| Classification | accuracy, balanced accuracy, macro/micro F1, precision, recall, ROC-AUC, PR-AUC, log loss, top-k | macro metrics for imbalance; define averaging |
| Regression | MAE, RMSE, MAPE/sMAPE (beware zeros), R², quantile/pinball loss | report in original units |
| Time series | MASE, sMAPE, CRPS for probabilistic forecasts | rolling-origin evaluation |
| Detection | COCO mAP@[.5:.95], AP50/75, AP by size, AR | use a standard implementation |
| Segmentation | mIoU, Dice, boundary metrics, per-class IoU | specify ignore index |
| Retrieval / ranking | Recall@K, MRR, nDCG@K, mAP | define relevance and cutoffs |
| LLM | perplexity/bits-per-byte, task accuracy via harnesses, pass@k for code, judged quality | fix prompts, templates, decoding |
| VLM / multimodal | see [vlm-multimodal](../vlm-multimodal/SKILL.md) | |
| RL | return over evaluation episodes with CIs across seeds | see [reinforcement-learning](../reinforcement-learning/SKILL.md) |

## Beyond the primary metric

- **Calibration:** reliability diagrams, ECE (state binning), Brier score; temperature scaling fitted on validation.
- **Robustness:** performance under corruptions, distribution shift splits, input perturbations.
- **Slices:** per-class, per-subgroup, per-data-source performance.
- **Fairness (where relevant and data permit):** group metrics (e.g. TPR/FPR gaps) with sample sizes; avoid inferring sensitive attributes.
- **Efficiency:** latency, throughput, memory (see [benchmarking-and-ablation](../benchmarking-and-ablation/SKILL.md)).

## Split discipline

- Training metrics: diagnostics only.
- Validation: model selection, early stopping, threshold and hyperparameter tuning.
- Test: final, ideally once; record every access in `EXPERIMENT_LOG.md`. Do not iterate against it.
- Cross-validation for small data, with groups/time respected.

## Error analysis

Inspect the largest errors and confusions; categorize failure types; check label errors (see [dataset-annotation](../dataset-annotation/SKILL.md)); link findings to hypotheses. Template: [ERROR_ANALYSIS.md](../../../templates/ERROR_ANALYSIS.md).

## Failure modes

Threshold tuned on test; metric implementations differing across experiments; macro vs. micro confusion; evaluating on auto-labeled data as if ground truth; reporting the max over seeds.

## Related skills

statistical-analysis, experiment-comparison, benchmarking-and-ablation, scientific-reporting.
