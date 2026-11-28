---
name: experiment-tracking
description: "Establishes run identifiers, run metadata, metric histories and artifact provenance using the AgAIRS experiment-record conventions, with optional local tracking tools. Use when starting runs that must be logged, resumed or compared later; for analyzing completed runs use experiment-comparison."
license: Apache-2.0
metadata:
  family: reproducibility
  version: "0.1.0"
---

# Experiment Tracking

## Activation

Establish durable run IDs, metric schemas, artifact provenance and optional local tracking; distinct from comparing completed runs.

## Inputs

State, metric definitions, storage and privacy policy. Read project state and inspect reusable utilities before creating new ones.

## Method

Use the identifier, run-metadata and metric-history conventions in [docs/experiment-records.md](../../../docs/experiment-records.md); do not invent a new format.

1. Define immutable run IDs, config snapshots, dataset/split fingerprints, seeds, revision and parent run.
2. Define phase, step/epoch, unit, counts, timestamp and reduction; preserve missing values.
3. Append raw logs locally and write artifacts atomically; optional local tracker only with approval and no external upload by default.
4. Record checkpoint paths, failures, status and resume relationships; omit secrets and raw private samples.
5. Expose histories to reusable visualization and comparison; preserve logs during tracker migration.

## Outputs

Run ledger, config snapshot, metrics schema and artifact inventory.

## Validation and failure modes

Check unique identity, step monotonicity within phase and evidence provenance; avoid duplicate steps or overwritten runs. Mark unexecuted checks NOT DONE and unmeasured recommendations UNVALIDATED; measured results must point to actual artifacts.

## Security and reproducibility

Follow the [constitution](../../../CONSTITUTION.md) and [methodology](../../../METHODOLOGY.md). Preserve original data, stay within authorized locations, ask before training, downloads, installs, transfers or resource-consuming runs, and record effective configuration, versions, seeds, split identity, budgets and failures. Reuse validated profiles and shared utilities where appropriate.

## Related skills

[experiment-comparison](../experiment-comparison/SKILL.md), [training-curves](../training-curves/SKILL.md), [reproducibility](../reproducibility/SKILL.md), [checkpoint-and-resume](../checkpoint-and-resume/SKILL.md).
