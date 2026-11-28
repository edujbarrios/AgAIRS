---
name: notebook-quality-audit
description: "Reviews existing Jupyter notebooks against the AgAIRS notebook standard — execution status, hidden state, duplicated code, hardcoded paths, unsupported claims and reproducibility. Use when asked to audit, review or check notebooks; for creating notebooks use research-notebooks."
license: Apache-2.0
metadata:
  family: notebooks
  version: "0.1.0"
---

# Notebook Quality Audit

## Activation

Audit existing notebooks for hidden state, scientific validity, reproducibility, readability and privacy; distinct from authoring a notebook.

## Inputs

Notebook, expected outputs, environment and execution authorization. Read project state and inspect reusable utilities before creating new ones.

## Method

1. Inspect metadata, cells, execution counts and outputs without running unknown code; flag hidden state, secrets and hardcoded paths.
2. Check split, metrics, baseline, config and evidence for claimed results.
3. Locate duplication and propose shared helpers without changing scientific semantics.
4. If authorized, execute a copy from a clean kernel in declared environment with bounded resources; compare actual artifacts.
5. Report severity, cell location, remediation and static versus executed status.

## Outputs

Prioritized audit and clean-run evidence if available.

## Validation and failure modes

Execution counts alone prove nothing; preserve original outputs and do not silently change parameters. Mark unexecuted checks NOT DONE and unmeasured recommendations UNVALIDATED; measured results must point to actual artifacts.

## Security and reproducibility

Follow the [constitution](../../../CONSTITUTION.md) and [methodology](../../../METHODOLOGY.md). Preserve original data, stay within authorized locations, ask before training, downloads, installs, transfers or resource-consuming runs, and record effective configuration, versions, seeds, split identity, budgets and failures. Reuse validated profiles and shared utilities where appropriate.

## Related skills

[research-notebooks](../research-notebooks/SKILL.md), [research-code-refactoring](../research-code-refactoring/SKILL.md), [reproducibility](../reproducibility/SKILL.md).
