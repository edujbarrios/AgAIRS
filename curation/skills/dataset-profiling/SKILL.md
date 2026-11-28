---
name: dataset-profiling
description: Performs exploratory data analysis and quality validation on a discovered dataset — statistical profiling, distributions, missing values, corrupted files, exact and near-duplicates, outliers, class imbalance, label consistency, leakage indicators and dataset visualization — for tabular, text, image, audio, video, time-series, graph, geospatial, 3D and multimodal data. Use after dataset-discovery when the user wants to understand data quality or before training.
license: Apache-2.0
metadata:
  family: datasets
  version: "0.1.0"
---

# Dataset profiling and validation

## Activation

EDA, data-quality checks, "is this dataset usable?", pre-training validation (Gate G1 in [METHODOLOGY.md](../../../METHODOLOGY.md)).

## Rules

- Read-only on originals; write derived artifacts (stats, thumbnails, reports) to the project.
- State **full vs. sampled** coverage for each statistic, with sample size and method (random, stratified, first-N — avoid first-N for conclusions).
- Profile **per split** if splits exist; compare splits.
- Never print sensitive raw content (personal data) into logs or notebooks; aggregate instead.

## Checks by category

| Check | Tabular | Text | Image | Audio/Video | Time series |
|---|---|---|---|---|---|
| Size & schema | rows, columns, dtypes | docs, length distribution (chars/tokens) | count, size/mode/bit-depth distribution | duration, sample rate, fps, codecs | series count, length, frequency |
| Missing | per-column rate, patterns | empty docs | unreadable files | silent/empty clips | gaps, irregular timestamps |
| Corruption | unparseable values | encoding errors | decoder failures, truncated | decode errors | non-monotonic time |
| Duplicates | exact rows; key duplicates | exact hash; near-dup (MinHash/n-gram) | exact hash; perceptual hash; embedding similarity | audio fingerprints | repeated windows |
| Outliers | robust z-score / IQR; isolation forest | extreme lengths, wrong language | extreme brightness, blank images | clipping, wrong rate | spikes, level shifts |
| Labels | class balance; target leakage columns | label distribution; annotator disagreement | balance; boxes outside image; tiny boxes | label/segment alignment | label lag |

Graph data: node/edge counts, degree distribution, isolated nodes, self-loops, connected components. Geospatial: CRS consistency, nodata, spatial clustering. 3D: unit/scale consistency, empty meshes.

## Leakage indicators

- Duplicates or near-duplicates **across** splits (hash and embedding-based).
- Shared group IDs across splits (patient, user, device, scene, document source).
- Features computed with future information (timestamps after the prediction time).
- Columns that are proxies for the target (IDs, post-outcome fields).
- Preprocessing fitted on all data (normalization statistics, vocabulary, imputation).

## Visualization

Distribution plots per feature/class, missingness matrix, class balance bar chart, sample grids per class (images), length histograms (text/audio), correlation heatmap (tabular, with caution). Use the project's shared plotting utilities ([scientific-visualization](../scientific-visualization/SKILL.md)).

## Outputs

`DATASET_CARD.md` (quality section), a profiling report with coverage statements, a list of blocking issues and recommended fixes (fixes produce **new derived versions**, never in-place edits).

## Failure modes

Concluding "no duplicates" from a 1% sample; computing statistics after augmentation; silently dropping corrupted files (record them).

## Related skills

dataset-discovery, dataset-splitting-and-versioning, data-pipelines, dataset-annotation.
