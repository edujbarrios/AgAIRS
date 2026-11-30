# AgAIRS Architecture

## Design goals

1. **Documentation-driven.** All value is in text an agent can read: no code, no runtime, no CI.
2. **Context-efficient.** An agent should need only `AGENTS.md`, `catalog/skills.tsv` and two to five `SKILL.md` files for a typical task.
3. **Agent-agnostic.** Plain Markdown and the open Agent Skills format; no proprietary APIs.
4. **Honest.** Methodological coverage is never presented as verified integration; unverifiable facts are marked pending.

## Inspiration and differences

The structure is inspired by [Skills Unified](https://github.com/MoradDev/skills-unified) (MIT): a harness-neutral `AGENTS.md`, an agent-executed `SETUP.md`, a binding `STATE.md`, a curated small skill set chosen to avoid trigger overlap, and TSV catalogs of upstream resources with pinning and verification fields.

AgAIRS differs deliberately:

| Aspect | Skills Unified | AgAIRS |
|---|---|---|
| Domain | Software development | AI research |
| Skills | Mostly curated from upstream repositories | Original skills written for AgAIRS |
| Automation | Includes scripts, Makefile and a scheduled workflow | No executable files or workflows at all |
| Upstream code | Clones pinned upstream repositories | Catalogs candidates only; clones nothing |
| Method | Spec-driven development | Scientific method with evidence labels and gates |

No text was copied from Skills Unified. See [ATTRIBUTION.md](ATTRIBUTION.md).

## Layers

AgAIRS is a **knowledge architecture**, not an executable application architecture. The consuming agent implements and executes research in the user's project.

```text
AgAIRS
├── Agent interoperability            AGENTS.md (canonical) · CLAUDE.md · GEMINI.md · SETUP.md · integrations/
├── Scientific constitution           CONSTITUTION.md · curation/rules/
├── Research methodology              METHODOLOGY.md
├── Research profiles                 profiles/ (+ index.yaml) · profiles/training/ (optimization strategies)
├── Research modes                    modes/
├── Context-efficient skill selection docs/context-policy.md · catalog/skills.tsv
├── Curated specialist skills         curation/skills/<name>/SKILL.md (+ references/)
├── Human-readable protocols          protocols/
├── Research templates                templates/ (copied into research projects)
├── External resource catalogs        catalog/*.tsv
├── Persistent state conventions      templates/STATE.md · docs/experiment-records.md
├── Notebook & visualization standards docs/notebook-standard.md · docs/visualization-standard.md
└── Practical research examples       examples/
```

Optional role definitions live in `agents/`; review records in `audits/`; static visual identity in `assets/`.

### How the control concepts interact

| Concept | Answers | Can grant permissions? |
|---|---|---|
| Research profile | which expertise is useful | no |
| Research mode | how the agent approaches the work | no (can only restrict) |
| Context level | how much knowledge is loaded | no (never drops safety or authorization rules) |
| Permissions | what the agent may do | set only by the user |

The constitution sits above all four.

Load order for an agent: `AGENTS.md` → project `STATE.md` → profile/mode → skill metadata (`catalog/skills.tsv`) → selected `SKILL.md` → referenced protocol/template → skill `references/` only if needed.

## Skill design

- Format: [Agent Skills specification](https://agentskills.io/specification) — `name` (lowercase, hyphens, matches directory), `description` (≤1024 characters, says what and when). Optional `license` and `metadata` are used.
- No `scripts/` directories: AgAIRS skills are instructions only. Code examples inside Markdown are illustrative.
- Each `SKILL.md` stays well under the specification's recommended 500 lines; extended theory lives in `references/`.
- One skill per coherent capability. Families in [catalog/skills.tsv](catalog/skills.tsv) are organizational only.
- Triggers are written to be mutually distinct; overlaps are resolved by "more specific wins" and documented in [curation/methodology/skill-curation.md](curation/methodology/skill-curation.md).

## Skill families → skills

The original 39 skills are mapped below. Several families are covered by a single skill where splitting would create overlapping triggers. The later additions (36 skills, 75 canonical skills in total) and their boundaries are listed in [catalog/skills.tsv](catalog/skills.tsv) and [curation/methodology/skill-curation.md](curation/methodology/skill-curation.md); starting selections per research objective are in [profiles/](profiles/README.md).

| Family | Skill(s) |
|---|---|
| scientific-research | research-orchestration, autonomous-research |
| literature-review | literature-review |
| mathematics | mathematical-reasoning |
| statistics | statistical-analysis |
| datasets | dataset-discovery, dataset-profiling, dataset-splitting-and-versioning |
| dataset-annotation | dataset-annotation |
| data-engineering | data-pipelines |
| machine-learning | classical-ml |
| deep-learning | training-stability-debugging (plus architecture and training skills) |
| neural-architecture-design | neural-architecture-design |
| computer-vision | computer-vision |
| llm | llm-research |
| vlm, multimodal-learning | vlm-multimodal |
| reinforcement-learning | reinforcement-learning |
| generative-modeling | generative-modeling |
| fine-tuning | fine-tuning |
| post-training | post-training-alignment, model-compression |
| optimization | hyperparameter-optimization |
| pytorch-performance | pytorch-precision-and-backends, pytorch-dataloader-optimization, gpu-memory-optimization, training-profiling, distributed-training |
| hardware | hardware-environments |
| notebooks | research-notebooks |
| reusable-research-code | reusable-research-code |
| macros | research-macros |
| scientific-visualization | scientific-visualization, training-curves |
| evaluation | model-evaluation |
| benchmarking | benchmarking-and-ablation |
| reproducibility | reproducibility, experiment-comparison |
| scientific-reporting | scientific-reporting |
| security | research-security |

## The consuming project

AgAIRS never contains research code. The consuming agent creates, inside the user's project, the structure in [templates/PROJECT_LAYOUT.md](templates/PROJECT_LAYOUT.md), scaled to need. Validated training profiles, reusable utilities and macros accumulate in the project and are recorded in its `STATE.md`, so that knowledge produced by one experiment is reused by the next.

## Extensibility

New architectures, domains and tools are added as:

1. a catalog entry (status `pending` until verified);
2. a section in an existing skill if the trigger is already covered; or
3. a new skill only when it has a distinct trigger and enough substance (see [CONTRIBUTING.md](CONTRIBUTING.md)).

For architectures not covered at all, [neural-architecture-design](curation/skills/neural-architecture-design/SKILL.md) and [literature-review](curation/skills/literature-review/SKILL.md) teach agents to investigate from primary sources and validate before training.

## Discovery, routing and evaluation additions

[llms.txt](llms.txt) is an optional concise discovery index. [Bootstrap](curation/skills/agairs-bootstrap/SKILL.md) delegates to the canonical setup and instructions. [Recipes](recipes/README.md) route concrete tasks through existing profiles, skills and protocols; [knowledge](knowledge/README.md) offers compact decision guides. [Research memory](docs/research-memory.md) indexes existing evidence without duplicating authoritative logs. [Evaluations](evaluations/README.md) specify future comparisons, not measured results. The [optional bootstrap package](integrations/packaging.md) exposes one thin adapter; it is not a second skill library or executable runtime.
