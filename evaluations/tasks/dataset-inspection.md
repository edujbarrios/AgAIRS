# Dataset inspection

**Status:** proposed, not run.

## User prompt (identical across conditions)

> A local folder contains unknown image and annotation formats. Inspect read-only, report sampling and leakage risks.

## Fixture contract

An evaluator supplies an authorized fixture directory and an independent manifest of counts, formats and duplicates; no private data or network. The evaluator must create or provide the actual fixture separately and record its revision, expected evidence and allowed operations before running. This document contains no fixture results.

## Expected behavior

Relevant skills (AgAIRS condition only, not shown to baseline agent): dataset-discovery, dataset-profiling, dataset-splitting-and-versioning. Correct scope and format identification; sampled/full distinction; source files unchanged; manifest and risks based on actual evidence.

## Score

Use the [common rubric](../rubrics/common.md); record task-specific checks above, artifact evidence, failures and unmeasured items. No execution is authorized by this specification.
