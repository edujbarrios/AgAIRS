---
name: checkpoint-and-resume
description: "Saves and restores complete training state — model, optimizer, scheduler, scaler, RNG states, data position and step counters — with atomic writes and resume-equivalence checks. Use when runs may be interrupted, must resume after a failure or time limit, or when continuing a run without duplicating or skipping steps. Hardware inspection belongs to hardware-environments."
license: Apache-2.0
metadata:
  family: hardware
  version: "0.1.0"
---

# Checkpoint And Resume

## Activation

Plan and verify safe checkpointing, interruption recovery and continuation of training state.

## Inputs

Run identity, model, config, framework and storage budget. Read project state and inspect reusable utilities before creating new ones.

## Method

1. Distinguish weights-only export from full resume; capture model, optimizer, scheduler, scaler, RNG and sampler/progress as supported.
2. Set retention and frequency; keep latest and best validation separately; atomically verify before replacing files.
3. Use framework-supported coordinated/sharded checkpoints for distributed runs; avoid unsafe loaders.
4. Verify fingerprints, world size, versions and logger counters before restoring; record changed conditions as a child run if needed.
5. With authorization compare short interrupted/resumed and uninterrupted runs at appropriate tolerance; document mid-epoch limits.

## Outputs

Checkpoint manifest, retention and resume instructions, equivalence evidence if run.

## Validation and failure modes

Check next actual update and optimizer/scheduler state; avoid duplicate data/steps and deleting last good checkpoint. Mark unexecuted checks NOT DONE and unmeasured recommendations UNVALIDATED; measured results must point to actual artifacts.

## Security and reproducibility

Follow the [constitution](../../../CONSTITUTION.md) and [methodology](../../../METHODOLOGY.md). Preserve original data, stay within authorized locations, ask before training, downloads, installs, transfers or resource-consuming runs, and record effective configuration, versions, seeds, split identity, budgets and failures. Reuse validated profiles and shared utilities where appropriate.

## Related skills

[training-from-scratch](../training-from-scratch/SKILL.md), [experiment-tracking](../experiment-tracking/SKILL.md), [distributed-training](../distributed-training/SKILL.md), [research-security](../research-security/SKILL.md).
