---
name: agairs-bootstrap
description: "Configure or discover AgAIRS in an authorized research project, or route an explicit AgAIRS request to its canonical skills. Use for first-time setup, missing registration or explicit bootstrap; not ordinary scientific planning."
license: Apache-2.0
metadata:
  family: scientific-research
  version: "0.1.0"
---

# agairs-bootstrap

## Activation

Configure or discover AgAIRS in an authorized research project, or route an explicit AgAIRS request to its canonical skills. Use for first-time setup, missing registration or explicit bootstrap; not ordinary scientific planning.

## Method

1. Find the canonical checkout from the user's supplied path, existing project pointer/state, or the documented default `$HOME/tools/AgAIRS` if readable; if unavailable ask for the path. Never search unrelated directories or download automatically.
2. Verify the checkout contains AGENTS.md, SETUP.md and catalog/skills.tsv; distinguish checkout from research project. Read the canonical instructions and constitution.
3. For first-time configuration, follow SETUP.md: inspect permitted environment, propose profile and smallest skill set, obtain grouped approval before writes, preserve existing instructions, record revision and stop after report.
4. For an initialized project, read its STATE.md, select relevant skills by profile/catalog and load canonical files on demand; do not repeat setup unless necessary.
5. If this skill was copied or installed alone, resolve references from canonical checkout, not from the discovery directory. If the checkout is inaccessible report a blocker, not a successful install.

## Outputs and validation

Setup proposal/report or selected skill paths and current project state. Check readable paths and actual registration; a skill invocation is not permission to train, install, use network or write outside approved scope. Mark unexecuted checks NOT DONE and estimates UNVALIDATED; cite actual project artifacts for measured claims.

## Boundaries

Follow the canonical constitution and project permissions. Preserve original data, record effective configuration, versions and evidence, and obtain authorization before resource-consuming execution or transfers. Resolve the following links from the canonical checkout.

## Related skills

[research-orchestration](../research-orchestration/SKILL.md), [research-security](../research-security/SKILL.md), [reproducibility](../reproducibility/SKILL.md).
