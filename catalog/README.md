# Catalogs

Tab-separated indexes that agents read to find skills and to choose external tools. Nothing in these catalogs is a dependency of AgAIRS. AgAIRS clones, installs and executes none of the listed resources.

| File | Contents |
|---|---|
| [skills.tsv](skills.tsv) | Every AgAIRS skill: name, family, path, trigger summary, related skills |
| [repos.tsv](repos.tsv) | Candidate external repositories with verification status |
| [frameworks.tsv](frameworks.tsv) | ML frameworks consuming agents may use |
| [tools.tsv](tools.tsv) | Experiment, notebook, optimization and visualization tools |
| [models.tsv](models.tsv) | Model sources and weight formats (not specific models) |
| [datasets.tsv](datasets.tsv) | Dataset sources and access considerations (not specific datasets) |
| [references.tsv](references.tsv) | Methodological references cited in skills |

## Columns for external resources

`name, url, category, purpose, activation_policy, license, reviewed_revision, verified_on, verification_status, security_considerations, attribution_requirements, notes`

### `activation_policy`

- `reference-only` — consulted for ideas or documentation; never activated as skills.
- `optional-tool` — may be used by the consuming agent in a research project when installed and authorized.
- `candidate-skill-source` — third-party skills that a user might add to their own project after reading every file; not bundled.

### `verification_status`

- `source-reviewed` — files beyond the README (e.g. source, catalogs, metadata) read at the pinned `reviewed_revision`; nothing installed or executed.
- `revision-pinned` — a specific revision was retrieved and its layout/licence confirmed; content only partly read.
- `docs-checked` — official documentation pages read on `verified_on`; not a runtime test.
- `readme-reviewed` — the resource's README or main page was read on `verified_on`; facts in AgAIRS are based on it; **no revision pinned**.
- `metadata-only` — information from secondary sources (registries, indexes); not read first-hand.
- `pending` — not yet verified. License shown as `pending` is unknown to AgAIRS; check upstream.
- `verified` — reserved for entries with a pinned `reviewed_revision` that a maintainer inspected. **No entry has this status yet.** Statuses never imply that a tool was installed, executed or runtime-tested.

Never change an entry to `verified` without recording the revision and date. Revisions are pinned by commit SHA.
