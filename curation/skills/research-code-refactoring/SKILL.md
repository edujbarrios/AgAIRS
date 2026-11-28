---
name: research-code-refactoring
description: "Consolidates existing duplicated research code into shared, tested utilities with behavior-preserving equivalence checks and staged replacement. Use when refactoring existing notebooks or scripts; for writing new shared code use reusable-research-code."
license: Apache-2.0
metadata:
  family: reusable-research-code
  version: "0.1.0"
---

# Research Code Refactoring

## Activation

Consolidate existing duplicated code while preserving behavior and experiment comparability; not greenfield abstraction.

## Inputs

Existing notebooks/modules, reference behavior, write scope. Read project state and inspect reusable utilities before creating new ones.

## Method

1. Inventory duplicated data, training, metric and plotting code; identify narrow shared interfaces.
2. Establish reference behavior with existing logs or small authorized fixtures and define tolerance.
3. Extract functions/modules or verified macros; keep parameters and side effects explicit and notebooks readable.
4. Check imports, backward compatibility and output/gradient equivalence; preserve splits, seed and scheduler semantics.
5. Update utility registry, consuming notebooks and state; document intentional behavioral changes separately.

## Outputs

Refactor plan, shared interfaces and before/after validation.

## Validation and failure modes

Mark equivalence untested if no execution; avoid global state, overabstraction and losing notebook evidence. Mark unexecuted checks NOT DONE and unmeasured recommendations UNVALIDATED; measured results must point to actual artifacts.

## Security and reproducibility

Follow the [constitution](../../../CONSTITUTION.md) and [methodology](../../../METHODOLOGY.md). Preserve original data, stay within authorized locations, ask before training, downloads, installs, transfers or resource-consuming runs, and record effective configuration, versions, seeds, split identity, budgets and failures. Reuse validated profiles and shared utilities where appropriate.

## Related skills

[reusable-research-code](../reusable-research-code/SKILL.md), [research-macros](../research-macros/SKILL.md), [notebook-quality-audit](../notebook-quality-audit/SKILL.md).
