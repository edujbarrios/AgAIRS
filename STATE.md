# STATE.md — AgAIRS repository development state

This file tracks the state of **AgAIRS itself** (the documentation repository). Research projects get their own `STATE.md` from [templates/STATE.md](templates/STATE.md); do not record research work here.

## Current objective

Establish the initial documentation, skill library, protocols, templates and catalogs (version 0.1.0).

## Current stage

Initial content drafted. Awaiting maintainer review.

## Status of components

| Component | Status |
|---|---|
| Root documents | Drafted |
| Constitution | Drafted |
| Skills (60) | Drafted; not yet reviewed by a second person |
| Protocols | Drafted |
| Templates | Drafted |
| Catalogs | Drafted; most external entries `pending` verification |
| Lispyn guidance | Based on Lispyn README only; no revision pinned |
| Agent integrations | Codex, Claude Code and Qwen Code discovery/invocation conventions checked against official docs; no end-to-end tests |
| Audits | None performed |

## Decisions

| Date | Decision | Reason |
|---|---|---|
| 2026-11-28 | No `scripts/` in any skill | Repository restriction: documentation only |
| 2026-11-28 | Original skills rather than imported upstream skills | Avoid licence mixing and trigger overlap; keep coherence |
| 2026-11-28 | 39 skills; several requested families merged | Avoid shallow, overlapping skills |
| 2026-11-28 | `docs/` and `assets/` directories not created | No content yet that warrants them |
| 2026-11-28 | Protocols grouped into topic files | 28 requested protocol topics share stages; grouping reduces duplication |

## Pending work

- Pin reviewed revisions for catalog entries and record verification dates.
- Verify native skill locations for the remaining agents in integrations/README.md; test Codex and Claude Code setup end-to-end when authorized.
- Pin a reviewed Lispyn revision and check its macro catalog against the guidance.
- Second-person review of all skills (see audits/README.md).

## Journal (append-only)

- 2026-11-28 — Initial content created.

- 2026-11-28 — Clarified agent onboarding, native skill registration, invocation, hosted/local boundaries and canonical reference resolution; documentation-only change. No agent session or experiment executed.

- 2026-11-28 — Streamlined the public README around research use cases and quick onboarding; retained detailed setup in the guides. Documentation only.
- 2026-11-28 — Added 21 specialist skills (60 total), catalog and router updates; documented Qwen Code and local model use. No execution or end-to-end validation performed.
