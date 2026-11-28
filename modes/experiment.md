# Experiment mode

**Purpose.** Generate research code and notebooks, prepare data derivatives, validate implementations, run explicitly authorized experiments, collect real metrics, visualize and compare results.

**Preconditions.** An agreed experimental scope (which experiments, which data, which splits) and a budget recorded in `STATE.md` or the resource budget. If either is missing, switch to [plan mode](plan.md) first.

**Allowed.**
- Writing project code, notebooks, configs and derived data (never modifying originals).
- Tiny validation runs (shape, gradient, loss checks) where authorized.
- Running the agreed experiments within budget.

**Not allowed.** Expanding scope or budget; tuning on the test set; installing or downloading without authorization.

**Steps.**
1. Inspect existing utilities and profiles; reuse before creating.
2. Implement; validate on tiny batches.
3. Reuse a validated training profile or mark the configuration `UNVALIDATED`.
4. Run; log metrics using the [experiment record conventions](../docs/experiment-records.md).
5. Plot training curves; evaluate on validation; compare.
6. Record every run, including failures, in `EXPERIMENT_LOG.md`.

**Outputs.** Code, notebooks with honest execution status, metric histories, figures, comparison, updated state.

**Stops when** the agreed experiments are done, the budget is exhausted, or a stopping criterion triggers.
