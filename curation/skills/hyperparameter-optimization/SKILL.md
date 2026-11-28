---
name: hyperparameter-optimization
description: Designs bounded hyperparameter and architecture searches — grid, random, Bayesian optimization (e.g. Optuna), Hyperband and successive halving, population-based training, evolutionary methods and neural architecture search — including multi-objective optimization and Pareto analysis of quality, latency, memory and cost. Use when tuning a model or comparing many configurations under a compute budget. Throughput settings belong to training-profiling, not here.
license: Apache-2.0
metadata:
  family: optimization
  version: "0.1.0"
---

# Hyperparameter and architecture optimization

## Activation

Tuning learning rate, regularization, architecture width/depth; NAS; multi-objective trade-offs.

## Separation of concerns

Hardware/throughput settings (precision, compile, workers) are fixed by the validated **training profile** before scientific search. Search only over parameters that change the learning outcome. Do not mix them in one search.

## Method

1. **Budget:** total trials, per-trial budget (steps/epochs/time), total GPU-hours, stopping rules. Record in the resource budget.
2. **Search space:** bounded, with sensible scales (log-uniform for LR and weight decay; categorical for optimizer type). Start from literature or the baseline recipe. Fewer dimensions is better; LR usually matters most.
3. **Strategy:**
   - ≤ 2–3 dimensions, cheap trials → grid or random.
   - More dimensions → random search or Bayesian optimization (TPE/GP).
   - Expensive trials with informative early metrics → Hyperband / successive halving / ASHA, or Optuna pruners.
   - Long training with schedules that evolve → population-based training.
   - Architecture spaces → evolutionary search, weight-sharing NAS (beware ranking correlation issues), or simple random search baselines (often competitive).
4. **Objective:** validation metric only — never the test set. For noisy objectives, average over seeds for top candidates.
5. **Multi-objective:** optimize e.g. quality and latency jointly; report the Pareto frontier; measure energy only if instrumentation exists.
6. **Confirm:** re-train the top-k configurations with multiple fresh seeds; then evaluate the selected one on the test set once.

## Recording

Store every trial (config, seed, metrics, status, duration) in a machine-readable file (Optuna storage, CSV/JSONL). Plot search history, parameter importance and the Pareto front with shared plotting utilities.

## Failure modes

Search space that excludes the baseline's values; over-optimizing a single validation split; early-stopping methods that favor fast-starting but worse configurations; reporting the best trial's validation score as the expected performance.

## Related skills

experiment-comparison, statistical-analysis, autonomous-research, neural-architecture-design. Protocol: [protocols/hyperparameter-optimization.md](../../../protocols/hyperparameter-optimization.md).

## Specialist routing

- For topology search use the specialist; keep training hyperparameter search here. See [neural-architecture-search](../neural-architecture-search/SKILL.md).
