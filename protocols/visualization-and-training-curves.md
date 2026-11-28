# Protocol: scientific visualization and training curve generation

**Purpose.** Produce consistent, truthful figures from real data using shared utilities.

**Preconditions.** Metric histories or evaluation outputs exist in machine-readable form; visualization style defined (or created now).

**Relevant skills.** scientific-visualization, training-curves, experiment-comparison, research-macros.

**Required inputs.** Data files; [VISUALIZATION_STYLE.md](../templates/VISUALIZATION_STYLE.md); experiment IDs; figure purpose.

## Stages

1. **Style** — load project style; create from template if absent (palette, sizes, units, naming).
2. **Utilities** — find existing plotting functions; create missing ones once in `src/visualization/`.
3. **Discover metrics** — list metrics actually logged per run.
4. **Training curves** — losses, task metrics, LR, gradient norm, systems metrics as available; correct step/epoch alignment; annotations (best checkpoint, early stop, LR changes, interruptions); raw + documented smoothing; seed bands.
5. **Evaluation figures** — confusion matrices, ROC/PR, calibration, error examples, comparisons with intervals, Pareto fronts.
6. **Captions and export** — caption with data, split, n; export per naming convention.
7. **Interpretation** — short Markdown notes; no claims beyond the data.

## Decision criteria

Plot only what informs the question; prefer intervals over bars without error; log scale when spanning orders of magnitude (state it).

## Expected outputs

Figures in `figures/<experiment_id>/`, utilities in `src/visualization/`, captions in notebooks/reports.

## Validation criteria

Every figure traceable to data files; axes labelled with units; consistent experiment colors; no fabricated or interpolated values.

## Failure handling

Missing metrics → explicit note; misaligned logging intervals → plot at native x positions.

## Resource considerations

Downsample very long histories for display only (keep raw data).

## Security considerations

Do not render sensitive raw samples (e.g. patient images) in shared reports without authorization.

## Completion criteria

Required training curves exist for every run with meaningful metrics; figures meet style and integrity checks.
