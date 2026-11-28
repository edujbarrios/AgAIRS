# Statistical methods — procedural notes

## Percentile bootstrap CI

1. Given per-unit scores $s_1..s_n$ (or per-unit predictions), draw $B$ resamples of size $n$ with replacement.
2. Compute the statistic on each resample (e.g. mean accuracy, macro-F1 recomputed from resampled predictions).
3. CI = $[q_{\alpha/2}, q_{1-\alpha/2}]$ of the bootstrap distribution.

For non-additive metrics (F1, AUC, mAP), recompute the metric on each resample; do not average per-example values.

## Paired bootstrap for two models

Resample example indices once per iteration; compute metric(A) − metric(B) on the same resample. CI of the difference; proportion of resamples ≤ 0 approximates a one-sided p-value.

## Wilson interval (proportion $\hat p$, n trials, z)

$$\frac{\hat p + \frac{z^2}{2n} \pm z\sqrt{\frac{\hat p(1-\hat p)}{n} + \frac{z^2}{4n^2}}}{1 + \frac{z^2}{n}}$$

## McNemar's test

Counts $b$ (A right, B wrong) and $c$ (A wrong, B right). With continuity correction, $\chi^2 = (|b-c|-1)^2/(b+c)$, 1 d.f. Use the exact binomial version when $b+c$ is small (< 25).

## Welch's t-test

Unequal variances; d.f. by Welch–Satterthwaite. With matched seeds (same seed controls data order and init for both configs), use the paired t-test on differences instead.

## Nadeau–Bengio corrected resampled t-test

For $J$ train/test resamples with test fraction $n_2/n_1$ (test/train sizes):
$t = \bar d / \sqrt{(1/J + n_2/n_1)\,\hat\sigma^2_d}$, with $J-1$ d.f.

## Multiple comparisons

- Holm–Bonferroni: sort p-values ascending; reject $H_{(i)}$ while $p_{(i)} \le \alpha/(m-i+1)$.
- Benjamini–Hochberg (FDR $q$): largest $k$ with $p_{(k)} \le (k/m) q$; reject $H_{(1..k)}$.

## Effect sizes

Report the raw difference in metric units first. Standardized effects (Cohen's d) are rarely meaningful across ML tasks.

## Permutation test (two groups of seed results)

Pool results, randomly reassign labels many times, compute the difference of means; p-value = fraction of permuted differences at least as extreme as observed. Exact enumeration is feasible for small seed counts.
