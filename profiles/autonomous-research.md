# Profile: autonomous-research

**Purpose.** Bounded, explicitly authorized multi-run experimentation toward a fixed objective.

**Activate when** the user authorizes the agent to iterate on its own with stated budgets and stopping criteria. Use together with [autonomous mode](../modes/autonomous.md).

| | Skills |
|---|---|
| Core | `autonomous-research`, `experiment-tracking`, `experiment-comparison`, `statistical-analysis`, `training-curves`, `checkpoint-and-resume` |
| Optional | `hyperparameter-optimization`, `neural-architecture-search`, `training-profiling`, `training-stability-debugging`, `benchmarking-and-ablation`, `scientific-reporting` |

**Protocols.** [autonomous-research](../protocols/autonomous-research.md), [hyperparameter-optimization](../protocols/hyperparameter-optimization.md).

**External tools (optional).** Optuna for bounded search; local experiment tracking.

**Expected artifacts.** Resource budget record; experiment log including discarded attempts; current-best record; final summary with budget consumption.

**Hardware.** Fixed per-run budget (steps, tokens or wall-clock) — state which; validated training profile reused.

**Datasets.** Evaluation code, splits and metrics frozen for the whole loop; test set excluded until the end.

**Reproducibility.** Every iteration recorded with code revision, config and seed; kept changes confirmed with a second seed when affordable.

**Metrics.** The single pre-agreed objective metric plus cost.

**Security.** No self-extension of budgets; no new downloads, installs or network use beyond authorization.

**Completion.** A stopping criterion triggered and a final report delivered.
