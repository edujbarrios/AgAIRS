---
name: dataset-splitting-and-versioning
description: Designs leakage-free train, validation and test splits (random, stratified, group-aware, temporal, spatial) and records dataset versions, fingerprints, manifests and data cards so experiments are comparable and reproducible. Use when creating or auditing splits, when a dataset changes, or when an experiment needs a precise dataset identity.
license: Apache-2.0
metadata:
  family: datasets
  version: "0.1.0"
---

# Dataset splitting and versioning

## Activation

Creating/validating splits; cross-validation design; recording dataset versions; dataset changes that may invalidate comparisons.

## Choosing a split strategy

| Data property | Strategy |
|---|---|
| i.i.d. examples, balanced | random split with fixed seed |
| Imbalanced classes | stratified split (multi-label: iterative stratification) |
| Multiple examples per entity (patient, user, video, document) | **group-aware** split (no group in two splits) |
| Temporal prediction | **temporal** split: train past, validate/test future; consider a gap to avoid boundary leakage |
| Spatial data | spatial blocking (tiles/regions) |
| Repeated measurements + imbalance | stratified group split |
| Small data | (repeated) k-fold CV with the above constraints; keep a final test set untouched if size allows |
| Hyperparameter search inside CV | nested CV |

Existing official splits (benchmarks) should be used as given for comparability; document any deviation.

## Method

1. Decide strategy and proportions; justify in `DECISIONS.md`.
2. Generate splits **deterministically** (seed + sorted IDs). Store split membership as ID lists (CSV/Parquet/JSON) in `datasets/manifests/`, not as copied files.
3. Verify: no ID/group overlap; class balance per split; temporal ordering; near-duplicate check across splits.
4. Fit preprocessing (scalers, vocabularies, imputers) **on train only**.
5. Freeze the test split; record who may access it and when.

## Versioning and fingerprints

- **Fingerprint** a dataset version by hashing a sorted manifest of (relative path, size, content hash) — e.g. SHA-256 of each file, then a hash of the manifest. For very large data, hash content of a documented subset plus full metadata, and say so.
- **Version** derived datasets with a name, parent version, transformation description and code revision.
- Tools (optional): DVC, Hugging Face dataset revisions, lakeFS, plain manifests in Git. Choose what the project already uses.
- Never commit private data into a public repository.

## Data card

Use [templates/DATASET_CARD.md](../../../templates/DATASET_CARD.md): source, licence, collection, composition, splits, fingerprints, known issues, sensitive attributes, intended use.

## Outputs

Split manifests, fingerprint record, data card, split validation report.

## Failure modes

Random split of grouped data (leakage); re-splitting with a new seed mid-project (breaks comparisons); stratifying on a label that is itself noisy without noting it.

## Related skills

dataset-profiling, data-pipelines, reproducibility, model-evaluation.
