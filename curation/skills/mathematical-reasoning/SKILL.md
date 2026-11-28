---
name: mathematical-reasoning
description: Provides mathematical foundations for AI research — linear algebra, matrix and tensor calculus, probability, information theory, numerical methods and optimization, automatic differentiation, and computational complexity. Use when deriving or checking a loss, gradient, layer or attention formula, analysing numerical stability, estimating complexity, or building a mathematical model of a phenomenon.
license: Apache-2.0
metadata:
  family: mathematics
  version: "0.1.0"
---

# Mathematical reasoning

## Activation

Deriving or verifying equations; custom layers, losses or optimizers; numerical instability; complexity analysis; mathematical modeling. Not needed for routine training of standard models.

## Method

1. **State notation** explicitly: shapes (e.g. $X \in \mathbb{R}^{B \times T \times d}$), indices, what is learned.
2. **Derive** the forward computation, then gradients (by hand or via autodiff reasoning), noting broadcasting and reductions.
3. **Check limits and special cases:** zero input, one token, uniform probabilities, very large/small magnitudes.
4. **Assess numerical stability:** overflow/underflow of `exp`, `log` of zero, division by near-zero, catastrophic cancellation, accumulation in low precision. Prefer stable formulations (log-sum-exp, `log_softmax` + NLL, `logsigmoid`, epsilon placement inside norms).
5. **Complexity:** time and memory in terms of batch $B$, sequence/spatial size, width $d$, depth $L$. Distinguish asymptotic complexity from wall-clock.
6. **Validate numerically** in the consuming project: compare autodiff gradients with finite differences on tiny float64 inputs (`torch.autograd.gradcheck`), and compare against a naive reference implementation.

## Guidance

- Keep exposition proportional: a standard CNN needs no derivations; a novel attention mechanism does.
- In notebooks, put key equations in Markdown cells next to the code that implements them.
- When a probability claim is made (e.g. calibration), state the random variable and the distribution it is taken over.

## Common failure modes

- Shape conventions that differ between derivation and code (batch-first vs. sequence-first).
- Gradients verified in float32 only (finite differences need float64).
- Confusing $\log$ bases in information-theoretic metrics (nats vs. bits); bits-per-byte vs. per-token perplexity.

## References

- [references/foundations.md](references/foundations.md) — compact formula sheet (stable softmax, cross-entropy, KL, attention cost, FLOPs rules of thumb, finite-difference checks).

## Related skills

neural-architecture-design, statistical-analysis, training-stability-debugging.
