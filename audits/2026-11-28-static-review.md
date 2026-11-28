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

Resolutions are recorded in the commits that follow this review and summarized in [CHANGELOG.md](../CHANGELOG.md).
