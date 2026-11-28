# Scientific visualization standard

The figure conventions consuming agents apply in research projects. Skills: [scientific-visualization](../curation/skills/scientific-visualization/SKILL.md), [training-curves](../curation/skills/training-curves/SKILL.md). Project-level record: [VISUALIZATION_STYLE.md](../templates/VISUALIZATION_STYLE.md) and its [declarative twin](../templates/declarative/visualization-style.example.yaml).

## Principles

1. Figures show **real data** from logs or evaluation outputs — never fabricated, interpolated or "illustrative" numbers presented as results.
2. One shared style per project; plotting code receives data and a style object.
3. Plotting code is written once as reusable functions and imported, not copied into notebooks.

## Conventions

| Element | Convention |
|---|---|
| Figure size | define named sizes (notebook, single-column, double-column) in the style; reuse them |
| Font hierarchy | title > axis label > tick label ≈ legend; readable at the export size |
| Axis labels | quantity and unit: "Validation loss (nats)", "Throughput (samples/s)", "Step (optimizer steps)" |
| Units | consistent across figures; state log scales explicitly |
| Legends | experiment identifiers or human-readable names mapped once; no default "line 1" labels |
| Color palettes | colorblind-safe categorical palette (e.g. Okabe–Ito); perceptually uniform sequential maps (e.g. viridis); diverging maps only for signed quantities |
| Experiment identity | a stable experiment → color/line-style mapping across every figure of the project |
| Line styles | train solid, validation dashed; smoothed curves solid with raw data at low opacity |
| Captions | what is shown, data and split, n (runs/seeds/examples), smoothing, uncertainty type |
| Multi-panel figures | panels share x-axis semantics; label panels (a), (b), …; one legend when series are shared |
| Metric naming | keys from the project [metrics schema](experiment-records.md); display names from the style |
| Missing metrics | gaps, not interpolation; note which runs lack a metric |
| Uncertainty | mean with a band (state std or CI and n); individual seeds optionally at low opacity; error bars on point estimates |
| Export | SVG or PDF for vector figures in reports; PNG for notebooks and raster-heavy plots (images, dense heatmaps); fixed DPI from the style |
| File naming | `figures/<experiment_id>/<figure_name>.<ext>`; comparison figures under `figures/comparisons/` |

## Choosing a library

| Library | Use when | Avoid when |
|---|---|---|
| Matplotlib | default for static, publication-quality and reproducible figures | — |
| Seaborn | statistical plots (distributions, grouped comparisons) on top of Matplotlib | heavy customization is needed |
| Plotly | interactive exploration in notebooks | static reports; adds a dependency |
| pandas plotting | quick looks during EDA | final figures |
| Other tools | task-specific needs (e.g. image grids, graph drawing) | an installed library already covers it |

Use what is installed; do not add a library for one figure.

## Reusable plotting interface

Suggested functions for the **research project** (these are not AgAIRS APIs): `plot_training_curves`, `plot_loss_curves`, `plot_metric_curves`, `plot_learning_rate`, `plot_gradient_norm`, `plot_confusion_matrix`, `plot_roc_curve`, `plot_precision_recall`, `plot_experiment_comparison`, `plot_ablation_results`, `plot_hyperparameter_search`, `plot_pareto_frontier`, `plot_memory_usage`, `plot_training_throughput`, `plot_dataset_distribution`, `plot_prediction_examples`, `plot_error_analysis`, `plot_architecture_comparison`.

Each function: explicit data inputs (records following the [metric history schema](experiment-records.md#metric-history-schema)); multiple experiments; configurable metrics; shared style; returns the figure; optional export path; explicit handling of missing metrics; meaningful units; deterministic ordering.

## Reusing the style across experiments

1. Create `configs/visualization-style.yaml` once (from the template).
2. A single loader returns a style object; every plotting function takes it as an argument.
3. Experiment colors are assigned once and stored in the style, so a run keeps its color in every figure.
4. Version the style; record the version in reproducibility metadata.

## Optional macro-based abstractions

Projects using Lispyn can use its documented plotting macros — `defplot` (reusable plot functions), `defcurve` (reusable curve styles), `compare-curves`, `plot-runs` — as described in [integrations/lispyn.md](../integrations/lispyn.md). The conventions above still apply.
