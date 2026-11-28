# Protocol: autonomous research

**Purpose.** Let an agent iterate on experiments with minimal supervision inside explicit, recorded limits.

**Preconditions.** Explicit user authorization; resource budget file; evaluation contract frozen; baseline measured; execution capability present.

**Relevant skills.** autonomous-research, research-orchestration, hyperparameter-optimization, experiment-comparison, training-profiling.

**Required inputs.** Objective metric; allowed changes (files/components); budgets: max experiments, max training time per run, max wall-clock, max GPU usage, max cost, max consecutive failures, target metric, minimum improvement δ over k runs.

## Stages (per iteration)

Hypothesize → Design → Implement → Validate → Optimize (only if workload changes) → Execute → Evaluate (validation only) → Visualize → Compare → Document → Refine (keep or revert).

## Between iterations

- Check budgets and stopping criteria; check for user cancellation.
- Append to `EXPERIMENT_LOG.md` and `STATE.md` journal.
- Every N iterations, re-run the current best with a new seed to detect noise-driven gains.

## Decision criteria

Keep a change only if it exceeds the predefined threshold (confirmed with a second seed when affordable). Discard otherwise and revert code.

## Expected outputs

Full log of attempts (kept and discarded), current best configuration with evidence, budget consumption summary, final report.

## Validation criteria

Evaluation code, splits and metrics unchanged during the loop (verify by hash); test set untouched until the end.

## Failure handling

Crash/NaN/OOM counts toward consecutive failures; after the limit, stop and report. Never extend budgets autonomously.

## Resource considerations

Count compilation, data preparation and evaluation in the budget.

## Security considerations

No new downloads, installs, network use or file scopes beyond authorization; no unrestricted loops.

## Completion criteria

A stopping criterion triggered; final summary delivered; state updated. Optional single test evaluation if authorized.
