# Contributing to AgAIRS

Thank you for helping improve AgAIRS. Because agents act on this text, accuracy matters more than volume.

## What we welcome

- Corrections of technical errors (API names, version requirements, statistical methods).
- Better primary references (official documentation, peer-reviewed papers).
- Verification of catalog entries (with revision and date).
- New sections in existing skills.
- New skills that have a distinct trigger and substantial, practical content.

## What we do not accept

- Executable files: Python, shell, JavaScript/TypeScript, notebooks (`.ipynb`), Dockerfiles, Makefiles.
- CI/CD, GitHub Actions, `.github/workflows/` or other automation.
- Bulk imports of third-party skill collections.
- Fabricated benchmarks, results, audits, references or compatibility claims.
- Marketing language or performance guarantees.

Code inside Markdown is allowed when it is clearly illustrative, short and correct for the stated library version.

## Writing a skill

Follow [curation/methodology/skill-curation.md](curation/methodology/skill-curation.md). Checklist:

- [ ] `name` matches the directory, lowercase, hyphens only, ≤64 characters.
- [ ] `description` ≤1024 characters, states what the skill does **and when to activate it**, and does not overlap other skills' triggers.
- [ ] Sections: activation, objectives, inputs, required capabilities, tools, foundations, method, implementation guidance, validation, outputs, failure modes, security, reproducibility, references, related skills (omit those that truly do not apply).
- [ ] Extended theory moved to `references/`.
- [ ] Every external claim has a reference you have read.
- [ ] `catalog/skills.tsv` updated.
- [ ] Cross-links checked.

## Catalog entries

Use the columns defined in [catalog/README.md](catalog/README.md). Set `verification_status` to `verified` only if you inspected the resource yourself, and record `reviewed_revision` and `verified_on`. Otherwise use `pending`.

## Pull requests

- One topic per pull request.
- Describe what you checked and how.
- Update [CHANGELOG.md](CHANGELOG.md) under *Unreleased*.
- By contributing you agree your contribution is licensed under Apache-2.0.

## Conduct

All participation follows [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).
