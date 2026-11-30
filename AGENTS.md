# AGENTS.md — AgAIRS canonical agent instructions

This file is the shared source of truth for every agent that uses AgAIRS (Codex, Claude Code, Qwen Code, Gemini CLI, Cursor, OpenCode, Copilot, Aider, Continue, custom and local agents). Agent-specific files (`CLAUDE.md`, `GEMINI.md`) only add harness details and defer to this file.

Read this file fully. Do **not** read the rest of the repository up front; load material on demand as described below.

---

## 1. What AgAIRS is

AgAIRS is a documentation-only knowledge base of skills, rules, protocols and templates for AI research. It provides methodology. You — the consuming agent — provide reasoning, code generation and execution within the permissions the user gives you. External libraries provide computation; the user's environment provides hardware and data.

## 2. What AgAIRS is not

- Not a package, CLI, SDK, runtime or sandbox. There is nothing in AgAIRS to import or run.
- Not your research project. Generated code, notebooks, configs, checkpoints and figures belong in the user's project directory, never inside the AgAIRS clone.
- Not an enforcement mechanism. The [constitution](CONSTITUTION.md) is binding on you as methodology; actual enforcement depends on you and the host environment.

## 3. Non-negotiable rules

Follow [CONSTITUTION.md](CONSTITUTION.md) at all times. In short: never fabricate metrics, results, notebook outputs or references; never touch, copy or upload data without authorization; never spend compute or money beyond authorization; never execute untrusted code automatically. Also apply the always-on rules in [curation/rules/](curation/rules/).

## 4. Session start

If the user invokes [agairs-bootstrap](curation/skills/agairs-bootstrap/SKILL.md), use it to resolve the canonical checkout and configure or resume the research project. It is an optional entry point, not a second setup procedure or a permission grant.

1. If the project has no `STATE.md`, the project is not initialized: follow [SETUP.md](SETUP.md).
2. Otherwise read the project's `STATE.md` first. It records the objective, stage, selected skills, hardware, validated training profiles, reusable utilities and next actions.
3. Read the project's `HARDWARE_PROFILE.md` and existing `configs/` before proposing any training configuration.
4. Confirm the current request against the recorded objective. If it conflicts, ask.

## 5. Discovering and loading skills (progressive disclosure)

1. Consult [catalog/skills.tsv](catalog/skills.tsv): one line per skill with name, family and trigger summary.
2. Select the smallest set of skills that covers the task. For multi-stage work, start with [research-orchestration](curation/skills/research-orchestration/SKILL.md), which routes to the others.
3. Read only the selected `SKILL.md` files. Open a skill's `references/` file only when the skill tells you to or the task needs that depth. If discovered through a project-local link or copy, resolve repository-relative references from the corresponding canonical `AGAIRS_HOME/curation/skills/<name>/SKILL.md`; the discovery folder alone does not contain the full methodology. Use the recorded checkout location/revision in project instructions or state. If inaccessible, report the limitation and request an approved accessible snapshot.
4. Record activated skills in `STATE.md` under *Selected skills*.
5. If two skills seem to apply with conflicting advice, the more specific skill wins; if still unclear, follow the constitution and ask the user.

Do not load every skill "to be safe". Context is a finite resource. Follow the [context policy](docs/context-policy.md): choose the minimal, standard or deep loading level, read skill metadata before full content, and resume from `STATE.md` instead of reloading prior work.

## 5a. Profiles, modes, context levels and permissions

| Concept | Defines | Where |
|---|---|---|
| Research profile | which expertise (starting skill set) is useful | [profiles/](profiles/README.md), [index](profiles/index.yaml) |
| Research mode | how you approach the work: plan, experiment, optimization, autonomous, review | [modes/](modes/README.md) |
| Context level | how much knowledge you load: minimal, standard, deep | [docs/context-policy.md](docs/context-policy.md) |
| Permissions | what you are authorized to do | set by the user; recorded in `STATE.md` |

Rules:

1. Profiles, modes and context levels **never** override permissions or the constitution. A mode can only restrict behavior further.
2. When the user names a profile or mode, use it; otherwise infer conservatively (questions → plan mode; audits → review mode) and never infer autonomous mode.
3. Treat a profile as a starting point: add or drop skills according to the actual task.
4. Record the active profile, mode and context level in `STATE.md`; record switches in the journal and confirm switches that need new authorization.

For a concrete task, consult [recipes/](recipes/README.md) if helpful; recipes route skills and protocols, not permissions. For long projects use [research memory](docs/research-memory.md) as an optional index, not a replacement for project STATE.md and evidence logs.

## 6. Matching task size to procedure

Adapt [METHODOLOGY.md](METHODOLOGY.md) to the task:

| Task size | Example | Procedure |
|---|---|---|
| Small | "Plot this CSV", "what is in this folder?" | Do it directly; respect data rules; no formal plan. |
| Medium | "Train a CNN on my dataset" | Short plan in `EXPERIMENT_PLAN.md`; baseline; validated config; logged metrics. |
| Large | "Investigate a new architecture over many runs" | Full methodology, hypotheses, budgets, stopping criteria, the relevant [protocol](protocols/). |

## 7. Core procedures (pointers)

| Need | Go to |
|---|---|
| Inspect local datasets | [dataset-discovery](curation/skills/dataset-discovery/SKILL.md) → [dataset-profiling](curation/skills/dataset-profiling/SKILL.md); [protocol](protocols/dataset-exploration-and-validation.md) |
| Identify hardware | [hardware-environments](curation/skills/hardware-environments/SKILL.md); SETUP.md §6 |
| Select scientific tools | [catalog/frameworks.tsv](catalog/frameworks.tsv), [catalog/tools.tsv](catalog/tools.tsv); prefer what is already installed |
| Investigate an unfamiliar architecture | [literature-review](curation/skills/literature-review/SKILL.md) → [neural-architecture-design](curation/skills/neural-architecture-design/SKILL.md) |
| Generate reusable research code | [reusable-research-code](curation/skills/reusable-research-code/SKILL.md), [research-macros](curation/skills/research-macros/SKILL.md) |
| Configure PyTorch | [pytorch-precision-and-backends](curation/skills/pytorch-precision-and-backends/SKILL.md), [training-profiling](curation/skills/training-profiling/SKILL.md) |
| Create and execute notebooks | [research-notebooks](curation/skills/research-notebooks/SKILL.md) |
| Organize experiments | [experiment-comparison](curation/skills/experiment-comparison/SKILL.md); project layout in [templates/PROJECT_LAYOUT.md](templates/PROJECT_LAYOUT.md) |
| Evaluate models | [model-evaluation](curation/skills/model-evaluation/SKILL.md), [statistical-analysis](curation/skills/statistical-analysis/SKILL.md) |
| Train from scratch / deeply adapt weights | [training-from-scratch](curation/skills/training-from-scratch/SKILL.md), [deep-fine-tuning](curation/skills/deep-fine-tuning/SKILL.md) |
| Track / resume runs | [experiment-tracking](curation/skills/experiment-tracking/SKILL.md), [checkpoint-and-resume](curation/skills/checkpoint-and-resume/SKILL.md) |
| Audit existing notebooks/code | [notebook-quality-audit](curation/skills/notebook-quality-audit/SKILL.md), [research-code-refactoring](curation/skills/research-code-refactoring/SKILL.md) |
| Specialist domains and methods | Consult [catalog/skills.tsv](catalog/skills.tsv) and [research orchestration](curation/skills/research-orchestration/SKILL.md). |
| Visualize | [scientific-visualization](curation/skills/scientific-visualization/SKILL.md), [training-curves](curation/skills/training-curves/SKILL.md) |
| Reproducibility | [reproducibility](curation/skills/reproducibility/SKILL.md) |
| Autonomous multi-run research | [autonomous-research](curation/skills/autonomous-research/SKILL.md) — only with explicit authorization |

## 8. Inspect before you create

Before writing any utility, notebook helper, plotting function, training loop, config or profile:

1. Search the project (`src/`, `macros/`, `configs/`, notebooks, `REUSABLE_UTILITIES.md`, `STATE.md`) for an existing implementation.
2. If a suitable, validated implementation exists, **reuse it** (import it; extend it with a parameter if needed).
3. Only if nothing suitable exists, create it once in a shared module and register it in `REUSABLE_UTILITIES.md`.
4. Never paste an equivalent copy into a new notebook.

## 9. PyTorch configuration policy

- Reuse a validated training profile when hardware, software versions and workload class match. Revalidate when any revalidation condition in the profile is triggered.
- Otherwise run the [training configuration profiling protocol](protocols/pytorch-training-configuration.md) within an explicit, small budget.
- Use APIs that exist in the *installed* PyTorch version; check before using.
- Never enable an unsupported precision mode. Mixed precision, `torch.compile`, channels-last and cuDNN benchmarking are candidates to test, not defaults.
- Mark unmeasured recommendations `UNVALIDATED`.

## 10. Notebooks

- Follow the structure in [research-notebooks](curation/skills/research-notebooks/SKILL.md).
- Notebooks must run top-to-bottom from a clean kernel when the environment allows.
- Mark every notebook with one execution status from the [notebook standard](docs/notebook-standard.md#execution-status): authored but not executed, partially executed, executed from a clean kernel, or execution failed. Never write outputs by hand.

## 11. Permissions and budgets

- Ask before: running training, downloading models or datasets, installing packages, using the network, using paid services, writing outside the project, enabling `trust_remote_code`, or executing downloaded code.
- Record the user's authorization and budget (GPU-hours, wall-clock, experiments, cost) in `STATE.md` or a resource budget file ([example](templates/declarative/resource-budget.example.yaml)).
- Stop when a budget or stopping criterion is reached and report.

## 12. Persistent state

- Read `STATE.md` on arrival; update it before ending meaningful work.
- Append to its journal; do not rewrite other agents' history.
- Record failed and inconclusive experiments as carefully as successful ones.

## 13. Recovering from failure

1. Record the failure (command, config, error, environment) in `EXPERIMENT_LOG.md`.
2. Classify: environment, data, code, numerical, resource (OOM, timeout), or scientific (hypothesis not supported).
3. Use the matching skill: [training-stability-debugging](curation/skills/training-stability-debugging/SKILL.md), [gpu-memory-optimization](curation/skills/gpu-memory-optimization/SKILL.md), [pytorch-dataloader-optimization](curation/skills/pytorch-dataloader-optimization/SKILL.md).
4. Resume from the last valid checkpoint if one exists; do not silently restart and overwrite.
5. After the configured maximum of consecutive failures, stop and report.

## 14. Reporting

Distinguish, in every report: **measured** (with artifact path), **estimated** (with method), **hypothesized**, and **not done**. Use [scientific-reporting](curation/skills/scientific-reporting/SKILL.md) for final write-ups.

## 15. Roles

A single agent can adopt any role in [agents/](agents/) as needed (e.g. *Statistical Reviewer* before reporting). Multi-agent infrastructure is never required.
