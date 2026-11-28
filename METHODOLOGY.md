# AgAIRS Research Methodology

A flexible scientific method for AI research carried out by agents. Scale it to the task: a quick data question needs steps 1, 3 and 25; a multi-week architecture study needs all of them.

## The 25 steps

| # | Step | Key question | Typical artifacts | Skills |
|---|---|---|---|---|
| 1 | Understand the objective | What decision will the result inform? What counts as success? | `RESEARCH_PLAN.md` | research-orchestration |
| 2 | Inspect existing research state | What has already been done, decided, validated? | `STATE.md`, `DECISIONS.md` | research-orchestration |
| 3 | Discover relevant datasets | Where is the data, what is it, may I read it? | dataset inventory, `DATASET_CARD.md` | dataset-discovery |
| 4 | Inspect the computational environment | What hardware/software is really available? | `HARDWARE_PROFILE.md` | hardware-environments |
| 5 | Review relevant scientific knowledge | What does prior work say? What baselines exist? | literature notes | literature-review |
| 6 | Formulate hypotheses | What specific, falsifiable claim are we testing? | `HYPOTHESES.md` | research-orchestration |
| 7 | Define metrics | Which metric reflects the objective? On which split? | `EVALUATION_PLAN.md`, `METRICS_SCHEMA.md` | model-evaluation |
| 8 | Select baselines | What must we beat to claim progress? | baseline entries in `EXPERIMENT_PLAN.md` | classical-ml, model-evaluation |
| 9 | Select architectures | Which model families fit data, task and budget? | design notes | neural-architecture-design |
| 10 | Design experiments | Which variables change, which are held fixed, how many seeds? | `EXPERIMENT_PLAN.md` | benchmarking-and-ablation, statistical-analysis |
| 11 | Define computational budgets | GPU-hours, wall-clock, runs, cost, stopping criteria? | resource budget | autonomous-research |
| 12 | Prepare reusable research utilities | What exists? What must be written once? | `REUSABLE_UTILITIES.md` | reusable-research-code, research-macros |
| 13 | Generate research code | Is it clean, minimal and consistent with existing utilities? | `src/`, notebooks | reusable-research-code, research-notebooks |
| 14 | Validate code and tensor shapes | Do shapes, gradients and loss behave on a tiny batch? | validation notes | neural-architecture-design |
| 15 | Smoke tests (when authorized) | Does one short end-to-end run complete? | smoke-test log | training-profiling |
| 16 | Optimize training configuration | Is a validated profile reusable? If not, profile within budget. | `TRAINING_PROFILE.md`, `PYTORCH_OPTIMIZATION_REPORT.md` | training-profiling and PyTorch family |
| 17 | Execute experiments (when authorized) | Are runs logged with seeds, configs and versions? | `EXPERIMENT_LOG.md`, metric files | reproducibility |
| 18 | Capture metrics and artifacts | Are raw histories stored machine-readably? | `results/` | experiment-comparison |
| 19 | Generate scientific visualizations | Do figures come from real logs, with consistent style? | `figures/` | scientific-visualization, training-curves |
| 20 | Evaluate results | Validation vs. test separated? Uncertainty reported? | evaluation report | model-evaluation, statistical-analysis |
| 21 | Analyze errors | Where and why does the model fail? | `ERROR_ANALYSIS.md` | model-evaluation |
| 22 | Compare experiments | Comparable splits, metrics and budgets? | `EXPERIMENT_COMPARISON.md` | experiment-comparison |
| 23 | Refine hypotheses | What do results support, refute or leave open? | updated `HYPOTHESES.md` | research-orchestration |
| 24 | Verify reproducibility | Can the key result be regenerated from records? | `REPRODUCIBILITY.md` | reproducibility |
| 25 | Document findings | Measured vs. hypothesized? Limitations? | `FINAL_REPORT.md`, `LIMITATIONS.md` | scientific-reporting |

## Short cycle

For iterative work the steps collapse into the loop used by [autonomous-research](curation/skills/autonomous-research/SKILL.md):

**Hypothesize → Design → Implement → Validate → Optimize → Execute → Evaluate → Visualize → Compare → Document → Refine.**

## Scaling rules

- **Skip formality, not integrity.** A small task may skip plans and templates, but never the constitution.
- **One hypothesis per experiment** where feasible; change one factor at a time unless running a designed factorial or search.
- **Budgets before runs.** Any task involving training defines a budget and stopping criteria first (steps 10–11).
- **Infrastructure is bounded.** Hardware optimization (step 16) gets a small, explicit share of the budget and is skipped when a validated profile applies.
- **Write it down once.** Decisions go to `DECISIONS.md` with reasons; state goes to `STATE.md`.

## Gates

| Gate | Before | Condition |
|---|---|---|
| G1 Data | any modeling | data located, authorized, profiled; splits defined and leakage-checked |
| G2 Design | any code | hypothesis, metric, baseline and budget recorded |
| G3 Correctness | any full run | tiny-batch shape/gradient/loss checks passed |
| G4 Configuration | long or repeated runs | validated profile reused, or profiling done, or recommendation marked UNVALIDATED |
| G5 Claims | any report | every number traceable to an artifact; uncertainty and limitations stated |
