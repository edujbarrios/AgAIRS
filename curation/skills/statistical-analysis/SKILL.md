---
name: statistical-analysis
description: Selects and applies statistical methods for ML experiments — confidence intervals, bootstrap, paired tests across seeds or folds, multiple-comparison control, effect sizes, power and sample-size reasoning, and Bayesian alternatives. Use when deciding whether one model or configuration is really better than another, when reporting uncertainty, or when designing how many seeds, folds or samples are needed.
license: Apache-2.0
metadata:
  family: statistics
  version: "0.1.0"
---

# Statistical analysis for ML experiments

## Activation

Comparing models or configurations; reporting metrics with uncertainty; deciding the number of seeds/folds; checking whether an improvement is meaningful.

## Principles

- Identify the **unit of replication**: seed, fold, dataset, or test example. Uncertainty statements must name it.
- Distinguish **variability due to training randomness** (seeds) from **sampling variability of the test set** (examples). Both may matter.
- Report **effect size with an interval**, not only a p-value.
- Pre-specify the comparison (metric, split, test) before seeing results.

## Method selection

| Situation | Recommended approach |
|---|---|
| One model, metric on a test set | Bootstrap CI over test examples (percentile or BCa); Wilson interval for accuracy-like proportions |
| Two models, same test set, same examples | Paired bootstrap over examples; McNemar's test for paired binary correctness |
| Two configurations, several seeds each | Report mean ± std and a CI over seeds; paired comparison if seeds are matched; Welch's t-test or a permutation test; with few seeds (<5), prefer reporting all values and a CI rather than a strong claim |
| k-fold cross-validation | Fold scores are correlated; avoid naive t-tests; use repeated CV with corrected tests (e.g. Nadeau–Bengio corrected resampled t-test) or report variability descriptively |
| Many configurations | Control multiplicity (Holm–Bonferroni, or Benjamini–Hochberg for FDR); or treat as exploration and confirm the winner on fresh seeds/data |
| Many datasets, several algorithms | Friedman test with post-hoc (e.g. Nemenyi), or per-dataset paired analyses |
| Need probability of improvement | Bayesian estimation (e.g. posterior over mean difference) — state the prior |

## Practical rules

- **Seeds:** for decisions, at least 3 seeds per configuration; more when differences are small relative to seed variance. Record all seeds.
- **Bootstrap:** ≥1,000 resamples for CIs (more for tails); resample the replication unit (e.g. images, documents, users — not frames of the same video).
- **Grouped data:** resample groups (cluster bootstrap) if test examples are clustered.
- **Do not** pick the best seed and report it as the result.
- **Do not** compute significance on the validation set used for model selection and claim it as a test result.

## Outputs

A results table with mean, spread, CI and n; the test used and its assumptions; a plain-language conclusion ("difference +1.2 [95% CI −0.3, 2.7] points over 5 seeds: inconclusive").

## Failure modes

Treating overlapping CIs as a test; ignoring pairing; over-claiming from 1–2 seeds; p-hacking via many unreported comparisons.

## References

- [references/methods.md](references/methods.md) — formulas and procedural notes for the methods above.
- Dietterich (1998), *Approximate Statistical Tests for Comparing Supervised Classification Learning Algorithms*, Neural Computation.
- Nadeau & Bengio (2003), *Inference for the Generalization Error*, Machine Learning.
- Demšar (2006), *Statistical Comparisons of Classifiers over Multiple Data Sets*, JMLR.

## Related skills

model-evaluation, experiment-comparison, benchmarking-and-ablation.
