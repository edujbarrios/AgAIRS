# Static repository review — 2026-11-28

**Type:** static documentation review by the consuming agent (Claude) on request of the maintainer.
**Not performed:** runtime integration testing, experimental validation, security scanning, independent human review.
**Revision reviewed:** `5dc0d3f` (main), 60 skills.

## Method

- Read the root entry documents, the skill catalog, every skill's frontmatter and the 21 specialist skills added in `274736b`.
- Lightweight read-only file inspection (not committed): skill count against `catalog/skills.tsv`, frontmatter fields, name-to-directory match, description length, relative Markdown link targets, TSV column counts, presence of executable files.
- Manual comparison of overlapping skill descriptions.

## Mechanical results

| Check | Result |
|---|---|
| Skill directories vs. `catalog/skills.tsv` | 60 = 60, names identical |
| `name` matches directory; Agent Skills naming rules | pass for all 60 |
| `description` ≤ 1024 characters | pass (95–594 characters) |
| Relative Markdown links | no broken targets |
| TSV column consistency | pass |
| Executable or prohibited files | none found |
| README skill badge | states 60; matches |

## Findings

| ID | Severity | Finding | Action |
|---|---|---|---|
| F1 | medium | The 21 specialist skills have short descriptions (95–155 characters) that state *what* but not *when*; their `Activation` section repeats the description verbatim. Model-invoked routing depends on the description. | Add explicit activation phrasing and boundary pointers to each description. |
| F2 | medium | Distillation is claimed by three skills: `post-training-alignment` (description and table), `model-compression` (description, routes to post-training) and `knowledge-distillation`. | Make `knowledge-distillation` the single owner; others route to it. |
| F3 | medium | `integrations/lispyn.md` and `research-macros` were based on the Lispyn README only, with no pinned revision. Lispyn now documents 89 macros and a CLI. | Re-verify against source and macro catalog at a pinned commit. |
| F4 | medium | `templates/STATE.md` lacks the AgAIRS path/revision, consuming agent, model, inference environment, profile, mode and context level, which are needed for cross-agent continuation. | Extend the template. |
| F5 | medium | The metric history schema lacks unit, aggregation, optimizer step, sample/token counters and a run identifier separate from the experiment identifier. | Extend schema and template consistently. |
| F6 | low | Notebook execution status is binary (executed / not executed); partial and failed executions cannot be recorded honestly. | Four-state status. |
| F7 | low | `training-curves` lists what to plot but gives little guidance on separating observations from causal explanations. | Add a diagnostic table with evidence requirements. |
| F8 | low | No guidance for a local inference server and a training job sharing one GPU, although the Qwen guide mentions it. | Add a dedicated strategy document. |
| F9 | low | The 21 specialist skills repeat an identical "Security and reproducibility" paragraph. It is short and points to the constitution, so duplication cost is small. | Keep; noted for future consolidation. |
| F10 | low | No starting skill sets for common research objectives; users must select from 60 skills. | Introduce research profiles. |
| F11 | info | Codex documentation URL used in `integrations/codex.md` now redirects. Not re-verified in this review. | Keep reference; mark for re-check. |

## Routing boundary review (requested pairs)

| Pair | Finding | Boundary after review |
|---|---|---|
| broad vs. specialist skills | broad skills already route to specialists via *Specialist routing* sections; specialists did not point back | specialist descriptions now name the broad skill to use instead |
| fine-tuning vs. deep-fine-tuning | consistent | fine-tuning selects the method; deep-fine-tuning executes full/selective adaptation |
| hyperparameter-optimization vs. neural-architecture-search | consistent | HPO = training hyperparameters; NAS = topology |
| research-notebooks vs. notebook-quality-audit | consistent | create vs. review |
| reusable-research-code vs. research-code-refactoring | consistent | new shared code vs. consolidation of existing code with equivalence checks |
| training-profiling vs. hardware optimization skills | consistent | profiling owns the procedure and profiles; precision/DataLoader/memory skills supply candidates |
| experiment-tracking vs. experiment-comparison | both defined their own record fields | single definition moved to `docs/experiment-records.md`; tracking writes, comparison reads |
| scientific-visualization vs. training-curves | consistent | style system and all figures vs. curves from training logs |
| model-compression vs. knowledge-distillation | **overlap (F2)** | knowledge-distillation is the single owner; compression and post-training route to it |
| research-orchestration vs. autonomous-research | consistent | planning/routing vs. authorized loops; autonomous mode is never inferred |

## Resolutions

| ID | Resolution |
|---|---|
| F1 | All 21 specialist descriptions rewritten with explicit activation and boundary phrasing (`docs: audit research skills…`). |
| F2 | Distillation removed from `post-training-alignment` and `model-compression` descriptions/tables; both route to `knowledge-distillation`; catalog and curation table updated. |
| F3 | Lispyn re-verified at `5d19e7a`; 89 catalog macros match 89 definitions; guidance rewritten. |
| F4 | `templates/STATE.md` extended (AgAIRS path/revision, registration, profile, mode, context level, agent environment table, authorized locations, checkpoint locations, cross-agent continuation). |
| F5 | Metric schema extended and centralized in `docs/experiment-records.md`. |
| F6 | Four-state notebook execution status in the notebook standard, skill, AGENTS.md and template. |
| F7 | Observation-versus-explanation table and special cases added to `training-curves`. |
| F8 | `profiles/training/local-agent-shared-gpu.md` added; hardware profile template records concurrent usage. |
| F9 | Kept as noted. |
| F10 | Research profiles introduced. |
| F11 | Recorded as pending in `integrations/codex.md` and the catalog. |

## Remaining

- Scientific correctness of all 60 skills has not been reviewed by an independent person.
- No runtime test of any agent integration.
- Ollama and vLLM options are referenced only generically; not verified.
