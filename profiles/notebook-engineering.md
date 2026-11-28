# Profile: notebook-engineering

**Purpose.** Professional, modular, reproducible notebooks and the shared research code behind them.

**Activate when** the user asks to create, clean up, review, parameterize or execute notebooks, or to remove duplicated research code.

| | Skills |
|---|---|
| Core | `research-notebooks`, `reusable-research-code`, `scientific-visualization`, `training-curves` |
| Optional | `notebook-quality-audit`, `research-code-refactoring`, `research-macros`, `experiment-tracking`, `experiment-comparison` |

**Protocols.** [notebooks](../protocols/notebooks.md), [reusable-code-and-macros](../protocols/reusable-code-and-macros.md), [visualization-and-training-curves](../protocols/visualization-and-training-curves.md).

**Standards.** [Notebook standard](../docs/notebook-standard.md), [visualization standard](../docs/visualization-standard.md).

**External tools (optional).** Jupyter, nbclient, papermill, jupytext; optional [Lispyn](../integrations/lispyn.md).

**Expected artifacts.** Notebook plan; shared modules registered in `REUSABLE_UTILITIES.md`; notebooks with an honest execution status; visualization style.

**Hardware.** Long training belongs in scripts or background jobs; notebooks analyze logged results.

**Datasets.** No machine-specific absolute paths in notebooks; paths come from configuration.

**Reproducibility.** Clean-kernel execution when authorized; environment and execution metadata in the notebook.

**Metrics.** Not applicable beyond the experiment's own metrics; review findings are categorized by severity.

**Security.** Do not execute notebooks from untrusted sources without review and authorization.

**Completion.** Notebooks follow the standard, import shared utilities, and carry an accurate execution status.
