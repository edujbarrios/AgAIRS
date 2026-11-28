# Example: autonomous research

> Instructional walkthrough. No real runs or results.

**Objective.** Let the agent iterate on improvements to a validation metric within explicit limits.

```text
Use the autonomous-research profile in autonomous mode. Objective: improve
val_macro_f1 over the baseline in E1. You may change only src/models and
configs/experiments. Limits: 20 experiments, 6 GPU-hours, 8 hours wall-clock,
no spending, stop after 3 consecutive failures, keep a change only if it improves
by at least 0.5 points on two seeds. Do not touch the test set. Stop if I write
STOP in STATE.md.
```

| | |
|---|---|
| Profile · mode | autonomous-research · autonomous |
| Skills | `autonomous-research`, `experiment-tracking`, `experiment-comparison`, `statistical-analysis`, `training-curves`, `checkpoint-and-resume` |
| Permissions | exactly as stated in the prompt and recorded in the resource budget |

**Stages.** Record limits and the frozen evaluation contract → confirm baseline record → loop: hypothesize → implement minimal change → validate on tiny batch → run within per-run budget → evaluate on validation → keep or revert → log → check limits and the cancellation signal → final report.

**Artifacts.** Resource budget record, experiment log with kept and discarded attempts, current-best record, final summary with budget used.

**Resources.** Validated training profile reused; compilation and evaluation count toward the budget.

**Validation criteria.** Evaluation code and splits unchanged (hash check); kept changes confirmed on a second seed; test set untouched until an authorized final evaluation.

**Failure modes.** Overfitting the validation split through many iterations; budget overrun from uncounted preprocessing; silent scope expansion.

**Follow-up prompts.**

```text
Re-run the current best with two fresh seeds.
Evaluate the final configuration once on the test set and write the final report.
```
