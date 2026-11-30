# Roadmap

Items are intentions, not commitments. No dates are promised.

## Direction

AgAIRS is a knowledge architecture: agent interoperability, scientific constitution, methodology, research profiles, research modes, context-efficient skill selection, curated skills, protocols, templates, catalogs, persistent state conventions, notebook and visualization standards, and practical examples. Growth should improve routing quality and correctness, not skill count.

## Near term

- Second-person review of all skills for scientific correctness and trigger overlap; record in `audits/`.
- Pin reviewed revisions for remaining catalog entries (most are `pending`).
- Re-verify Codex documentation (the previously cited URL redirects) and the Gemini CLI, Cursor, Copilot and OpenCode conventions.
- Verify Ollama and vLLM memory-control options against their official documentation and cite them in the shared-GPU strategy.
- First end-to-end setup tests in Claude Code, Codex and Qwen Code, recorded as runtime tests (none performed yet).

## Medium term

- Additional `references/` files: detection/segmentation metric details, RL evaluation, distributed checkpoint formats.
- More worked examples, always without fabricated results.
- Runtime-test the optional bootstrap-only package when authorized; retain selective registration (see [integrations/packaging.md](integrations/packaging.md)).
- Run the proposed [agent evaluations](evaluations/README.md) only with explicit budgets and authorization; publish actual evidence, not speculative results.
- Translations, if contributors volunteer and can maintain them.

## Explicit non-goals

- Executable code, packages, CLIs or notebooks inside AgAIRS.
- CI/CD, GitHub Actions or scheduled automation.
- Bundling third-party skill collections wholesale.
- Claims of benchmark results or performance guarantees.
- Adding skills to increase the count.
