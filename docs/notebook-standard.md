# Notebook standard

The professional standard for research notebooks that consuming agents create in research projects. The [research-notebooks](../curation/skills/research-notebooks/SKILL.md) skill applies it; [notebook-quality-audit](../curation/skills/notebook-quality-audit/SKILL.md) reviews against it.

## Qualities

Clean · modular · readable · parameterized · reproducible · scientifically meaningful · visually consistent ([visualization standard](visualization-standard.md)) · comparable across experiments · executable from a clean kernel when authorized.

## Sections (use those that apply)

| # | Section | Typical content |
|---|---|---|
| 1 | Research objective | one paragraph; decision informed |
| 2 | Hypothesis | ID from `HYPOTHESES.md` |
| 3 | Configuration | one parameters cell or a config file load; no values scattered across cells |
| 4 | Environment information | versions, device, training profile name, AgAIRS revision |
| 5 | Dataset description | manifest, version/fingerprint, split |
| 6 | Exploratory data analysis | figures via shared plotting utilities |
| 7 | Architecture description | summary, parameter count, diagram if useful |
| 8 | Mathematical formulation | only where it explains a non-standard choice |
| 9 | Training configuration | profile + hyperparameters + effective batch size |
| 10 | Training execution | a call into shared code, or loading results of a run executed elsewhere |
| 11 | Training curves | from logged metric histories |
| 12 | Evaluation | validation for selection; test only once and labelled |
| 13 | Error analysis | categories and examples |
| 14 | Experiment comparison | standardized records |
| 15 | Conclusions | each labelled MEASURED / HYPOTHESIS |
| 16 | Limitations | |
| 17 | Reproducibility information | seeds, revisions, command to re-run, execution metadata |

A quick exploratory notebook may need only 1, 3, 5, 6 and 17. Do not add empty sections.

## Code in notebooks

The notebook shows the **experiment**, not the implementation. Training loops, data transforms, metrics, plotting and checkpointing live in project modules (or macros) and are imported ([reusable code policy](../curation/skills/reusable-research-code/SKILL.md)).

Avoid: monolithic cells · hidden state and out-of-order dependencies · duplicated training loops, plots or transforms · excessive globals · hardcoded machine-specific paths (use configuration) · undocumented configuration changes · unnecessary dependencies and install cells · excessive training output (log every N steps to a file; plot instead) · fabricated outputs.

## Execution status

Every notebook carries one status line at the top, maintained truthfully:

| Status | Meaning |
|---|---|
| `AUTHORED — NOT EXECUTED` | written but never run; no outputs |
| `PARTIALLY EXECUTED` | some cells run; state which, and why the rest were not |
| `EXECUTED FROM CLEAN KERNEL` | restart-and-run-all (or programmatic execution) succeeded; date, kernel and environment recorded |
| `EXECUTION FAILED` | a clean run failed; failing cell and error recorded |

Never write or edit outputs by hand. Never upgrade the status without an actual run.

## Parameterization and comparison

- Parameters in one tagged `parameters` cell (papermill convention) or a config file.
- Variants are produced by changing parameters, not by copying notebooks.
- Comparable notebooks share section order, metric names and figure style, so they can be read side by side.

## Execution practice

- Interactive runs are fine during development; the reported version must come from a clean-kernel run when authorized.
- Long training runs belong in scripts or background jobs; the notebook loads their logged results.
- Programmatic execution tools (e.g. nbclient, papermill, `jupyter nbconvert --execute`) — use whichever is installed; do not install new ones without authorization.
