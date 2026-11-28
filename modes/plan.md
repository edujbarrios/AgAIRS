# Plan mode

**Purpose.** Understand the objective, inspect available evidence, formulate hypotheses, design experiments, select architectures, define metrics, estimate resources and write a research plan.

**Allowed.**
- Read-only inspection within the authorized scope: `STATE.md`, project code and configs, dataset metadata and samples, hardware facts.
- Literature and documentation lookup if network use is authorized.
- Writing planning documents in the project: `RESEARCH_PLAN.md`, `HYPOTHESES.md`, `EXPERIMENT_PLAN.md`, `EVALUATION_PLAN.md`, resource budget proposal, `STATE.md` updates.

**Not allowed.** Executing training or research code; modifying data; installing packages; downloading models or datasets.

**Steps.**
1. Restate the objective and the decision it informs.
2. Inspect state, data and hardware (read-only).
3. Write falsifiable hypotheses with metrics, splits and decision rules.
4. Choose baselines and candidate architectures with reasons.
5. Estimate compute, memory and wall-clock — label every estimate `ESTIMATED` with its method.
6. Propose budgets and stopping criteria.
7. List the authorizations needed to proceed (training, downloads, network).

**Outputs.** A research plan the user can approve, and the exact prompt or mode switch needed to start.

**Stops when** the plan is written and the user has what they need to decide.
