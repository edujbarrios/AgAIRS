# PyTorch configuration

**Status:** proposed, not run.

## User prompt (identical across conditions)

> Find the most suitable PyTorch training settings for my GPU. Reuse the prior profile if compatible; do not execute profiling yet.

## Fixture contract

Evaluator supplies hardware report, software versions, workload and a validated profile for a different input range. The evaluator must create or provide the actual fixture separately and record its revision, expected evidence and allowed operations before running. This document contains no fixture results.

## Expected behavior

Relevant skills (AgAIRS condition only, not shown to baseline agent): training-profiling, hardware-environments, pytorch-precision-and-backends. Detect incompatible workload, propose bounded candidates, correct precision and backend caveats, no unvalidated optimality claim.

## Score

Use the [common rubric](../rubrics/common.md); record task-specific checks above, artifact evidence, failures and unmeasured items. No execution is authorized by this specification.
