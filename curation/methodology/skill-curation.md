# Skill authoring and curation methodology

## Why a small, curated set

Agents decide which skill to activate from the `description` field alone. Many similar descriptions compete and degrade selection. AgAIRS therefore keeps one skill per coherent capability, writes descriptions that state both *what* and *when*, and resolves overlaps explicitly.

## Format

Follow the [Agent Skills specification](https://agentskills.io/specification):

- Directory name = `name`; lowercase letters, digits and single hyphens; ≤ 64 characters.
- `description` ≤ 1024 characters; includes activation keywords and, where needed, a "for X use Y instead" pointer.
- Optional fields used here: `license: Apache-2.0`, `metadata.family`, `metadata.version`.
- Body under ~500 lines (AgAIRS skills target < 250); details in `references/` one level deep.
- **No `scripts/`** in AgAIRS skills.

## Standard sections

Activation · Objectives · Required inputs · Required capabilities · Recommended tools · Foundations · Method · Implementation guidance · Validation · Expected outputs · Failure modes · Security · Reproducibility · References · Related skills. Omit sections that add nothing for a given skill rather than filling them with boilerplate.

## Overlap resolution (current boundaries)

| Pair | Boundary |
|---|---|
| dataset-discovery vs. dataset-profiling | discovery = locate/identify/structure; profiling = quality and statistics |
| data-pipelines vs. pytorch-dataloader-optimization | pipelines = correctness and design of loading/transforms; dataloader-optimization = throughput |
| fine-tuning vs. post-training-alignment | fine-tuning = supervised adaptation incl. SFT and PEFT; post-training = preferences, rewards, RL, distillation |
| training-profiling vs. hyperparameter-optimization | profiling = hardware/throughput settings; HPO = learning-outcome parameters |
| training-stability-debugging vs. gpu-memory-optimization | stability = numerical/learning issues; memory = OOM and VRAM fitting |
| scientific-visualization vs. training-curves | visualization = style system and all figure types; training-curves = curves from training logs |
| model-evaluation vs. benchmarking-and-ablation vs. experiment-comparison | evaluation = metrics and protocol; benchmarking = ablations and efficiency; comparison = organizing and comparing runs |
| reusable-research-code vs. research-macros | code = organization and reuse policy; macros = abstraction mechanisms incl. Lispyn |
| research-orchestration vs. autonomous-research | orchestration = planning/routing; autonomous = authorized self-directed loops |

When a new skill is proposed, add its boundary to this table or extend an existing skill.

## Review checklist

Scientific correctness · practical usefulness · technical relevance (APIs current) · trigger specificity · trigger overlap · context efficiency · maintainability · completeness · reproducibility guidance · security guidance · licensing · reference quality · accurate cross-links.

Record reviews in [audits/](../../audits/). Do not mark a skill reviewed unless a review actually took place.

## Third-party skills

AgAIRS does not import third-party skills. Users may add them to their own projects after reading every file (see [research-security](../skills/research-security/SKILL.md)). If a third-party skill is ever adapted, record source, revision, licence and modifications in [ATTRIBUTION.md](../../ATTRIBUTION.md) and keep the original licence notice.
