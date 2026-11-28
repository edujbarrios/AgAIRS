---
name: scientific-visualization
description: Establishes a reusable scientific visualization system in the research project — shared style (figure sizes, fonts, palettes, line styles, grids, units, metric names, export settings, file naming), reusable plotting functions for metrics, confusion matrices, ROC and PR curves, distributions, experiment comparisons, ablations, hyperparameter searches, Pareto fronts, memory and throughput, dataset distributions, prediction examples and error analysis — using Matplotlib, Seaborn, Plotly or pandas. Use whenever figures are produced. For training curves specifically, also use training-curves.
license: Apache-2.0
metadata:
  family: scientific-visualization
  version: "0.1.0"
---

# Scientific visualization

## Activation

Any figure in a notebook or report; creating plotting utilities; making figures consistent across experiments.

The project-wide conventions (sizes, fonts, palettes, captions, multi-panel layout, uncertainty, export formats, naming) are defined once in the [visualization standard](../../../docs/visualization-standard.md); this skill applies them.

## Library choice

Matplotlib (default for static, publication-quality figures), Seaborn (statistical plots on top of Matplotlib), Plotly (interactive exploration), pandas plotting (quick looks). Use what is installed; do not require all of them.

## Style system

Define the style **once** in the project ([VISUALIZATION_STYLE template](../../../templates/VISUALIZATION_STYLE.md); [declarative example](../../../templates/declarative/visualization-style.example.yaml)):

- figure sizes (single/double column, notebook), DPI, font family and sizes;
- a colorblind-safe categorical palette; a mapping from **experiment ID → color/line style** that stays stable across figures;
- sequential and diverging colormaps (perceptually uniform);
- grid, spines, legend placement;
- metric display names and units (e.g. `val_loss` → "Validation loss (nats)");
- export formats (PNG for notebooks; SVG/PDF for reports) and naming: `figures/<experiment_id>/<figure_name>.<ext>`.

Keep style separate from data: plotting functions receive data and a style object.

## Reusable plotting interface (generated once in the project)

Illustrative names — these are **not** AgAIRS APIs; the consuming agent implements what the project needs:
`plot_training_curves`, `plot_loss_curves`, `plot_metric_curves`, `plot_learning_rate`, `plot_gradient_norm`, `plot_confusion_matrix`, `plot_roc_curve`, `plot_precision_recall`, `plot_metric_distribution`, `plot_experiment_comparison`, `plot_ablation_results`, `plot_hyperparameter_search`, `plot_pareto_frontier`, `plot_memory_usage`, `plot_training_throughput`, `plot_dataset_distribution`, `plot_prediction_examples`, `plot_error_analysis`, `plot_architecture_comparison`.

Each function should:

- accept explicit data inputs (DataFrames/arrays/metric records) — no reading globals;
- support multiple experiments and configurable metrics;
- apply the shared style;
- return the `Figure` (and axes) for further customization; display in notebooks;
- optionally export to a path;
- handle missing metrics explicitly (skip with a logged message, never interpolate silently);
- keep meaningful axis labels with units;
- produce reproducible output (fixed ordering, seeds for any sampling of examples).

Illustrative signature:

```python
def plot_metric_curves(
    histories: Mapping[str, pd.DataFrame],   # experiment_id -> long-format metric history
    metrics: Sequence[str],
    *, x: Literal["step", "epoch"] = "step",
    style: PlotStyle,
    path: Path | None = None,
) -> Figure: ...
```

## Choosing charts

| Question | Chart |
|---|---|
| Trend over training | line (step/epoch) |
| Compare a few configurations | point estimates with error bars / CIs; avoid bar charts for small differences without intervals |
| Distribution | histogram/KDE/violin/box; ECDF for comparisons |
| Classification errors | confusion matrix (normalized and counts) |
| Threshold trade-offs | ROC and PR curves (PR for imbalance) |
| Trade-off between objectives | scatter with Pareto front |
| Hyperparameter effects | parallel coordinates; slice plots; importance |
| Qualitative | grids of predictions with ground truth and errors |

## Integrity

Plot only real data from logs or evaluation outputs. Label axes and units; start bar axes at zero; do not truncate axes to exaggerate differences; show variability when multiple seeds exist; caption each figure (what, data, split, n).

## Related skills

training-curves, experiment-comparison, research-macros, research-notebooks. Protocol: [protocols/visualization-and-training-curves.md](../../../protocols/visualization-and-training-curves.md).
