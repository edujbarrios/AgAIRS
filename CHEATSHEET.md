# AgAIRS Cheatsheet

## Prompts

| Goal | Say to your agent |
|---|---|
| First-time setup | [One-command setup](README.md#2-start-your-agent-in-the-research-project); no manual chat prompt required for supported CLIs. |
| Resume | Start the agent normally in the initialized project; if needed, ask it to read `STATE.md`. |
| Pick expertise | "Use the `<profile>` research profile." ([profiles](profiles/README.md)) |
| Pick approach | "Use plan / experiment / optimization / review mode." ([modes](modes/README.md)) — autonomous only when you set limits |
| Small local model | "Use minimal context; name the skill explicitly." ([context policy](docs/context-policy.md)) |
| Audit | "Review my notebooks in review mode; change nothing." |
| Explore data | "Profile `<path>` read-only; tell me if you sampled." |
| Hardware tuning | "Find a training profile for this GPU within `<N>` minutes; reuse it afterwards." |
| Debug | "Training diverges at step `<k>`; investigate systematically." |
| Compare | "Compare runs `<ids>`; same split and budget; show variability." |
| Autonomous | "Run up to `<N>` experiments / `<H>` GPU-hours to improve `<metric>`; stop after `<k>` failures." |

## Agent shortcuts

| Agent | Start in your research project | Invoke a registered skill |
|---|---|---|
| [Codex CLI / IDE](integrations/codex.md) | `codex` or open project in IDE | `$dataset-discovery` or `/skills` |
| [Claude Code](integrations/claude-code.md) | `claude` | `/dataset-discovery` |
| [Qwen Code](integrations/qwen-code.md) | `qwen` with configured provider | `/dataset-discovery` when registered |
| Other agents | Open project with file access | Ask to read the canonical `SKILL.md` |

Use the [one-command setup](README.md#2-start-your-agent-in-the-research-project) first, or the [short fallback request](QUICKSTART.md#without-a-cli). If a skill is missing, check registration and the canonical path, or use the Markdown fallback.

## Where things live

| In AgAIRS (read-only methodology) | In your project (generated) |
|---|---|
| `AGENTS.md`, `CONSTITUTION.md` | `STATE.md`, `AGENTS.md` pointer |
| `curation/skills/*/SKILL.md` | `src/`, `macros/`, notebooks |
| `templates/*.md` | `configs/`, `experiments/`, `reports/` |
| `protocols/*.md` | `results/`, `figures/`, `checkpoints/` |

## Evidence labels

`MEASURED` (artifact path) · `ESTIMATED` (method) · `HYPOTHESIS` · `UNVALIDATED` (config not profiled) · `NOT DONE`

## Before any training run

1. `STATE.md` read? Existing profile reusable?
2. Baseline defined? Metric and split fixed? Test set untouched?
3. Shapes, gradients, loss on a tiny batch checked?
4. Budget and stopping criteria recorded? Authorization given?
5. Seeds, versions, effective batch size, precision logged?

## Skill families → skills

| Family | Skills |
|---|---|
| research / method | research-orchestration, literature-review, autonomous-research, scientific-reporting |
| math & stats | mathematical-reasoning, statistical-analysis |
| data | dataset-discovery, dataset-profiling, dataset-splitting-and-versioning, data-pipelines, dataset-annotation |
| modeling | classical-ml, neural-architecture-design, computer-vision, llm-research, vlm-multimodal, reinforcement-learning, generative-modeling |
| training | fine-tuning, post-training-alignment, model-compression, hyperparameter-optimization, training-stability-debugging |
| PyTorch & hardware | pytorch-precision-and-backends, pytorch-dataloader-optimization, gpu-memory-optimization, training-profiling, distributed-training, hardware-environments |
| code & notebooks | reusable-research-code, research-macros, research-notebooks |
| results | scientific-visualization, training-curves, model-evaluation, benchmarking-and-ablation, experiment-comparison, reproducibility |
| advanced training | training-from-scratch, deep-fine-tuning, neural-architecture-search, custom-loss-functions, custom-optimizers, model-inspection |
| lifecycle | experiment-tracking, checkpoint-and-resume, notebook-quality-audit, research-code-refactoring, model-export-and-inference |
| specialist methods | mechanistic-interpretability, continual-learning, self-supervised-learning, knowledge-distillation |
| domains | time-series-research, graph-neural-networks, scientific-machine-learning, physics-informed-networks, audio-and-speech, video-understanding |
| safety | research-security |
