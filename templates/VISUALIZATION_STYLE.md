# Visualization style — v<version>

Declarative twin: `configs/visualization-style.yaml` (see AgAIRS `templates/declarative/visualization-style.example.yaml`).

## Figures
- Sizes: notebook <w×h in>, single-column <…>, double-column <…>
- DPI: screen <…>, export <…>
- Fonts: family <…>, sizes title/label/tick/legend <…>

## Colors
- Categorical palette (colorblind-safe): <list>
- Experiment → color/line style mapping: <table or rule; stable across figures>
- Sequential colormap: <e.g. viridis> · Diverging: <e.g. a perceptually uniform diverging map>

## Axes and legends
- Grid: <style> · Spines: <…> · Legend placement: <…>
- Metric display names and units:
| Key | Display | Unit |
|---|---|---|
| `train_loss` | Training loss | nats |

## Lines
Train: solid · Validation: dashed · Smoothed: solid with raw at low alpha · Seed band: shaded (std | 95% CI — state)

## Export
Formats: PNG (notebooks), SVG/PDF (reports) · Naming: `figures/<experiment_id>/<figure>.<ext>`

## Captions
What is shown, data/split, n, smoothing, uncertainty type.
