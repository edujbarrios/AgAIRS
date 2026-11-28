# Profile: reinforcement-learning

**Purpose.** Sequential decision-making with environments or logged interaction data.

**Activate when** an agent acts in an environment, or the task is offline RL or bandits. For RL-based LLM alignment use [llm-research](llm-research.md).

| | Skills |
|---|---|
| Core | `reinforcement-learning`, `statistical-analysis`, `training-curves`, `experiment-tracking`, `experiment-comparison` |
| Optional | `hyperparameter-optimization`, `neural-architecture-design`, `training-stability-debugging`, `checkpoint-and-resume`, `continual-learning` |

**Protocols.** [evaluation-ablation-and-comparison](../protocols/evaluation-ablation-and-comparison.md), [hyperparameter-optimization](../protocols/hyperparameter-optimization.md).

**External tools (optional).** Gymnasium-style environments; well-tested baseline implementations.

**Expected artifacts.** Environment verification; random and heuristic baselines; learning curves over environment steps with variability bands.

**Hardware.** Often CPU-bound by simulation; vectorized environments.

**Datasets.** Offline data: record behavior-policy provenance.

**Reproducibility.** Environment version and wrappers, seeds per run, evaluation episode count.

**Metrics.** Evaluation return with bootstrap CIs or interquartile mean across ≥5 seeds where feasible.

**Security.** Custom environments are code; review before running.

**Completion.** Comparison at equal environment steps with uncertainty.
