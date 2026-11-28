# Protocol: hyperparameter optimization

**Purpose.** Tune learning-outcome hyperparameters within a bounded budget and confirm results robustly.

**Preconditions.** Validated (or explicitly unvalidated) training profile fixed; baseline recipe; evaluation contract; budget authorized.

**Relevant skills.** hyperparameter-optimization, experiment-comparison, statistical-analysis, training-curves.

**Required inputs.** Parameters to tune and ranges; per-trial and total budget; objective(s).

## Stages

1. **Define** search space (bounded, includes baseline values), objective(s) on validation, strategy, pruning rule, total budget.
2. **Pilot** a few trials to check cost per trial and metric noise.
3. **Search** — record every trial (config, seed, metrics, status, duration).
4. **Analyze** — search history, parameter importance, Pareto front for multi-objective.
5. **Confirm** — retrain top-k with fresh seeds; compare with statistics.
6. **Test** — final selection evaluated once.
7. **Record** — selected configuration, search log, conclusions.

## Decision criteria

Choose strategy by dimensionality and trial cost (see skill). Stop at budget, convergence of best value, or no improvement over N trials.

## Expected outputs

Trial log, analysis figures, selected configuration, confirmation results.

## Validation criteria

Test set unused during search; noise level estimated; confirmation with multiple seeds.

## Failure handling

Many failed trials → narrow the space or fix instability; pruner bias → verify on a few unpruned trials.

## Resource considerations

Parallel trials only within authorized resources; account for evaluation cost.

## Security considerations

Distributed search frameworks (e.g. Ray) must not start remote resources without authorization.

## Completion criteria

Selected configuration confirmed or the search reported inconclusive.
