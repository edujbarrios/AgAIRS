# Example: notebook engineering

> Instructional walkthrough. No real notebooks or outputs.

**Objective.** Turn several copy-pasted experiment notebooks into clean notebooks that share one implementation.

```text
Use the notebook-engineering profile in review mode. Review the notebooks in
notebooks/ against the AgAIRS notebook standard. List duplicated training loops,
plotting code and transforms, hidden state and hardcoded paths. Do not change
anything yet.
```

| | |
|---|---|
| Profile · mode | notebook-engineering · review → experiment |
| Skills | `notebook-quality-audit`, `research-code-refactoring`, `reusable-research-code`, `research-notebooks`, `scientific-visualization` |
| Permissions | review: read-only; refactoring: write project code and notebooks after approval; clean-kernel execution if authorized |

**Stages.** Review report with findings by severity → plan of shared modules → extract functions into `src/` → equivalence check on a small fixture (old vs. new outputs) → replace copies with imports → apply the section structure and shared style → set honest execution status → clean-kernel execution when authorized.

**Artifacts.** Review report, shared modules registered in `REUSABLE_UTILITIES.md`, refactored notebooks with status lines.

**Resources.** Equivalence checks on tiny fixtures, not full training.

**Validation criteria.** No duplicated implementations remain; equivalence recorded; status `EXECUTED FROM CLEAN KERNEL` only after an actual run.

**Failure modes.** Refactoring and changing behavior in the same step; leaving stale outputs that no longer match the code.

**Follow-up prompts.**

```text
Switch to experiment mode and apply the refactoring plan.
Parameterize the notebook so the three variants come from one file.
```
