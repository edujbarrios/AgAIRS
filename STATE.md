# STATE.md — AgAIRS repository development state

This file tracks the state of **AgAIRS itself** (the documentation repository). Research projects get their own `STATE.md` from [templates/STATE.md](templates/STATE.md); do not record research work here.

## Current objective

Turn the skill collection into a coherent research knowledge stack: profiles, modes, context policy, standards and verified integrations.

## Current stage

Research intelligence upgrade committed (unreleased). Awaiting maintainer review and first runtime tests.

## Status of components

| Component | Status |
|---|---|
| Root documents | Drafted |
| Constitution | Drafted |
| Skills (75) | Drafted; not yet reviewed by a second person |
| Protocols | Drafted |
| Templates | Drafted |
| Catalogs | Drafted; most external entries `pending` verification |
| Profiles (14) and training strategies (7) | Drafted |
| Modes (5) | Drafted |
| Recipes (12), knowledge guides (9), evaluation tasks (8) | Drafted; evaluations not run |
| Bootstrap packaging | Optional single-entry adapter; manifests documentation-checked, runtime untested |
| Standards (context, notebook, visualization, experiment records) | Drafted |
| Lispyn guidance | Source and macro catalog reviewed at `5d19e7a`; not installed or executed |
| Agent integrations | Claude Code, Codex and Qwen Code conventions checked against official docs (Codex URL now redirects; re-check pending); no end-to-end tests |
| Audits | Static reviews 2026-11-28 and 2026-11-30 (see `audits/`); no runtime, security or independent review |

## Decisions

| Date | Decision | Reason |
|---|---|---|
| 2026-11-28 | No `scripts/` in any skill | Repository restriction: documentation only |
| 2026-11-28 | Original skills rather than imported upstream skills | Avoid licence mixing and trigger overlap; keep coherence |
| 2026-11-28 | 39 skills; several requested families merged | Avoid shallow, overlapping skills |
| 2026-11-28 | `docs/` and `assets/` directories not created | No content yet that warrants them |
| 2026-11-28 | Protocols grouped into topic files | 28 requested protocol topics share stages; grouping reduces duplication |
| 2026-11-28 | `docs/` and `assets/` now created (supersedes the earlier decision) | Standards and visual identity now warrant them |
| 2026-11-28 | Profiles reference skills; they contain no methodology | Single source of truth; avoids duplication |
| 2026-11-28 | No plugin/extension manifests | Enabled plugins keep every skill description in context; conflicts with the context policy |
| 2026-11-28 | Skill count unchanged at 60 | Improvements were routing and standards, not new skills |

## Pending work

- Pin reviewed revisions for catalog entries and record verification dates.
- Verify native skill locations for the remaining agents in integrations/README.md; test Codex and Claude Code setup end-to-end when authorized.
- Re-check Codex skill documentation after its URL redirect; verify Ollama and vLLM memory options for the shared-GPU strategy.
- Second-person review of all skills (see audits/README.md).
- First runtime setup tests in Claude Code, Codex and Qwen Code.

## Journal (append-only)

- 2026-11-28 — Initial content created.

- 2026-11-28 — Clarified agent onboarding, native skill registration, invocation, hosted/local boundaries and canonical reference resolution; documentation-only change. No agent session or experiment executed.

- 2026-11-28 — Streamlined the public README around research use cases and quick onboarding; retained detailed setup in the guides. Documentation only.
- 2026-11-28 — Added 21 specialist skills (60 total), catalog and router updates; documented Qwen Code and local model use. No execution or end-to-end validation performed.
- 2026-11-28 — Research intelligence upgrade (Claude, at maintainer's request): static review, profiles, modes, context policy, integrations, training strategies, notebook/visualization/record standards, Lispyn re-verification at `5d19e7a`, examples, skill routing fixes, visual identity, README. Documentation only; nothing installed, downloaded or executed.
- 2026-11-28 — Refined the README for human and agent discovery, preserved the setup anchors and synchronized the Quickstart prompt. Verified 60 skill files and 14 research profiles in the repository tree. No runtime or experimental validation performed.
- 2026-11-30 — Added native one-command interactive setup for Claude Code, Codex and Qwen Code; aligned setup, Quickstart and integration guides. Verified launch syntax against official docs, not by executing agent sessions. No scripts, GitHub Actions or training runs introduced.
- 2026-11-30 — Added llms.txt, 15 canonical skills (75 total), 12 recipes, optional research memory indexes, experiment prioritization, nine knowledge guides, eight proposed evaluation tasks and an optional bootstrap-only package. The prior no-packaging decision is superseded only for this minimal adapter. No runtime tests, experiments, installations or benchmark results.
- 2026-11-30 — Verified expansion catalog/tree consistency and added-link file targets; recorded scope and limitations in `audits/2026-11-30-expansion-static-review.md`.
