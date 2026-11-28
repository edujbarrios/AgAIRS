# Roadmap

Items are intentions, not commitments. No dates are promised.

## Near term

- Manual review of every skill for scientific correctness and trigger overlap; record results in `audits/`.
- Pin reviewed revisions and verification dates for catalog entries (currently mostly `pending`).
- Pin a reviewed Lispyn revision; cross-check the macro names cited in `integrations/lispyn.md` against its macro catalog.
- Verify and document native skill installation for each agent in `integrations/README.md`.

## Medium term

- Additional `references/` files where skills currently point to primary documentation only (e.g. segmentation and detection metrics details, RL evaluation).
- More worked examples in `examples/` (still without fabricated results).
- Optional plugin/extension manifests for agents that support declarative packaging, once their formats are verified. Manifests must remain declarative.
- Translations, if contributors volunteer and can maintain them.

## Explicit non-goals

- Executable code, packages, CLIs or notebooks inside AgAIRS.
- CI/CD, GitHub Actions or scheduled automation.
- Bundling third-party skill collections wholesale.
- Claims of benchmark results or performance guarantees.
