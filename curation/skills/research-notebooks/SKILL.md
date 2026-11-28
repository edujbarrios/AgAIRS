---
name: research-notebooks
description: Creates, organizes, executes, debugs, parameterizes and validates professional Jupyter research notebooks — standard section structure, clean-kernel top-to-bottom execution, kernel management, parameterization (e.g. papermill), programmatic execution (e.g. nbclient), visual design, output hygiene, honest executed/unexecuted status and notebook-to-Python conversion. Use whenever a notebook is created, run, cleaned up or reviewed.
license: Apache-2.0
metadata:
  family: notebooks
  version: "0.1.0"
---

# Research notebooks

## Activation

Creating or editing `.ipynb` notebooks in the research project; executing them; converting notebooks to modules.

## Standard structure (include sections that apply)

1. Title, research objective
2. Experimental hypothesis
3. Imports (from project modules; no `pip install` cells unless the project explicitly uses dependency cells)
4. Configuration (one cell; or load from `configs/`)
5. Environment and hardware information (versions, device, profile name)
6. Dataset description (version, fingerprint, split)
7. Exploratory data analysis
8. Data preprocessing
9. Model architecture
10. Mathematical foundations (only where useful)
11. Training configuration (profile + hyperparameters, effective batch size)
12. Model training
13. Training visualizations
14. Model evaluation
15. Error analysis
16. Experiment comparison
17. Conclusions (labelled MEASURED / HYPOTHESIS)
18. Limitations
19. Reproducibility information (seeds, versions, code revision, command to re-run)

Template plan: [templates/NOTEBOOK_PLAN.md](../../../templates/NOTEBOOK_PLAN.md).

## Code and execution rules

- Markdown cells explain decisions and interpret results; code cells do one coherent thing.
- Reusable or complex logic lives in `src/` and is imported ([reusable-research-code](../reusable-research-code/SKILL.md)).
- No reliance on out-of-order execution or hidden state; no variables defined only in deleted cells.
- Must run **top-to-bottom from a clean kernel** when environment and permissions allow. Verify by restarting and running all (or executing programmatically, e.g. `jupyter nbconvert --to notebook --execute`, nbclient or papermill — whichever is installed).
- Parameterize via a tagged `parameters` cell (papermill convention) or a config file, not by editing code.
- Long training belongs in scripts or background jobs; the notebook loads logged metrics and checkpoints for analysis when runs exceed interactive time.
- Kernel: record the kernel name and environment; use a project-specific kernel.

## Executed vs. unexecuted

Use exactly one of the four statuses from the [notebook standard](../../../docs/notebook-standard.md#execution-status) at the top of every notebook: `AUTHORED — NOT EXECUTED`, `PARTIALLY EXECUTED` (say which cells and why), `EXECUTED FROM CLEAN KERNEL` (date, kernel, environment), or `EXECUTION FAILED` (failing cell and error).

- Outputs exist only because cells ran. Never write, edit or paste outputs by hand. Never fabricate figures or numbers.
- Never upgrade a status without an actual run.

## Visual design

Required: consistent heading levels; logical sections; clear LaTeX notation; meaningful comments; descriptive variable names; type annotations in project modules; concise cells; shared visualization style; tables via DataFrames or Markdown; readable legends; captions for figures (Markdown cell below each figure).

Avoid: decoration and emojis; repeated explanations; long unstructured cells; hundreds of lines of training logs (use a progress bar with low refresh rate or log every N steps to file and plot); unreadable figures; inconsistent colors; installation commands; hidden state; large embedded data dumps.

## Output hygiene

Clear outputs before committing *unexecuted* drafts; keep outputs in the executed, reported version; keep notebooks small (save large outputs as files and load them).

## Debugging

Reproduce failures from a clean kernel; isolate into a function in `src/` and test there; check working directory and relative paths; watch for stale imports (restart after module edits unless autoreload is in use).

## Notebook → Python

When a notebook stabilizes, move functions into modules and keep the notebook as a thin narrative. Tools such as `jupyter nbconvert --to script` or jupytext can help; review the result rather than committing it blindly.

## Security

Do not execute notebooks obtained from untrusted sources without review and authorization (they run arbitrary code).

## Related skills

reusable-research-code, scientific-visualization, training-curves, reproducibility, research-macros. Protocol: [protocols/notebooks.md](../../../protocols/notebooks.md).

## Specialist routing

- For an explicit review of an existing notebook use the audit specialist. See [notebook-quality-audit](../notebook-quality-audit/SKILL.md).
