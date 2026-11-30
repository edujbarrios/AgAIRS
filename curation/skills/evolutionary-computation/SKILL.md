---
name: evolutionary-computation
description: "Research evolutionary algorithms and neuroevolution for parameter, policy or architecture search under explicit evaluation budgets."
license: Apache-2.0
metadata:
  family: optimization
  version: "0.1.0"
---

# evolutionary-computation

## Activation

Research evolutionary algorithms and neuroevolution for parameter, policy or architecture search under explicit evaluation budgets.

## Method

1. Specify representation, valid search space, fitness, population, variation and selection; establish random-search baseline.
2. Define evaluation budget in actual evaluations and compute, seed policy and constraints; distinguish noisy fitness from final quality.
3. Track lineage, invalid candidates, duplicates and failed evaluations; use controlled mutation/crossover and diversity monitoring.
4. Compare at matched budget against simple search and relevant alternatives; independently evaluate finalists with held-out data/seeds.
5. Report fitness curves, resource cost, diversity and sensitivity; do not claim optimality from stochastic search.

## Outputs and validation

Search contract, lineage ledger and independent comparison. Verify fitness/test separation, budget accounting and valid candidates. Mark unexecuted checks NOT DONE and estimates UNVALIDATED; cite actual project artifacts for measured claims.

## Boundaries

Follow the canonical constitution and project permissions. Preserve original data, record effective configuration, versions and evidence, and obtain authorization before resource-consuming execution or transfers. Resolve the following links from the canonical checkout.

## Related skills

[neural-architecture-search](../neural-architecture-search/SKILL.md), [hyperparameter-optimization](../hyperparameter-optimization/SKILL.md), [reinforcement-learning](../reinforcement-learning/SKILL.md).
