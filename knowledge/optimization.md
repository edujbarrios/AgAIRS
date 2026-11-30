# Optimization decisions

Separate learning quality from throughput. Compare optimizers at equal tuning budgets; record effective optimizer updates, batch sizes and LR schedule. Profile backend changes on comparable workloads, with warm-up, synchronization and state restoration. A short timing run does not establish convergence.

## Load next, only as needed

- [training-profiling](../curation/skills/training-profiling/SKILL.md)
- [hyperparameter-optimization](../curation/skills/hyperparameter-optimization/SKILL.md)
- [custom-optimizers](../curation/skills/custom-optimizers/SKILL.md)

External reading starting point: https://pytorch.org/docs/stable/optim.html (verify installed version and current documentation before using; not a new dependency or verified integration).
