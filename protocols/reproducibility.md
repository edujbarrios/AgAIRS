# Protocol: reproducibility

**Purpose.** Make every reported result regenerable from stored records, and verify it.

**Preconditions.** Experiments recorded per the reproducibility skill.

**Relevant skills.** reproducibility, dataset-splitting-and-versioning, experiment-comparison, training-profiling.

**Required inputs.** Experiment records, configs, manifests, environment records, code revision.

## Stages

1. **Capture (during work)** — data fingerprint and split IDs; model ID/revision and checkpoint hash; config and profile; seeds; backend/precision flags; software lock; hardware; code commit (+ dirty flag); metric definitions; visualization style version.
2. **Package** — [REPRODUCIBILITY.md](../templates/REPRODUCIBILITY.md) per key result with exact commands.
3. **Verify** (when authorized) — fresh environment from lock; fingerprint check; re-run with recorded seeds; compare within tolerance appropriate to the determinism level.
4. **Report** — reproduced / within tolerance / not reproduced, with discrepancies and nondeterminism sources.

## Decision criteria

Tolerance: bitwise only under deterministic settings on the same stack; otherwise statistical agreement across seeds.

## Expected outputs

Reproducibility record and verification result.

## Validation criteria

A third party could re-run from the record without asking questions.

## Failure handling

Missing records → mark result "not reproducible from records" and record what is missing; do not reconstruct values from memory.

## Resource considerations

Verify the most important results first.

## Security considerations

Records must not contain credentials or private data.

## Completion criteria

Each reported result has a reproducibility record and verification status.
