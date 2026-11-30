# Audits

This directory records reviews of AgAIRS. Each entry states what was reviewed, by whom (public identifier), when, the method, findings and resulting changes. Do not add entries for reviews that did not take place.

**Performed so far:** one static documentation review by an AI agent. **Not performed:** security scanning, independent human review, runtime integration testing, experimental validation.

| Review type | Meaning |
|---|---|
| Static documentation review | files read and checked mechanically and by reading; nothing executed |
| Official documentation verification | external conventions compared with official documentation pages |
| Runtime integration test | AgAIRS used end-to-end in an agent session — none yet |
| Experimental validation | research outcomes measured — none yet |

## Log

| Date | Scope | Reviewer | Method | Findings | Changes |
|---|---|---|---|---|---|
| 2026-11-28 | All 60 skills, catalogs, integrations, templates | Claude (AI agent), on the maintainer's request | Static documentation review + official documentation checks for Claude Code and Qwen Code; Lispyn source read at a pinned revision | [2026-11-28-static-review.md](2026-11-28-static-review.md) | Resolutions listed in the same file |

## Suggested next reviews

1. Independent scientific and API review of the PyTorch performance family against a specific PyTorch version.
2. Statistical-analysis skill and references (formulas, recommendations).
3. Catalog verification: pin revisions and licences for remaining `pending` entries.
4. Runtime setup tests in Claude Code, Codex and Qwen Code.
5. Ollama and vLLM memory options for the shared-GPU strategy.

- [2026-11-30 expansion static consistency check](2026-11-30-expansion-static-review.md): catalog/tree, newly added link file targets and packaging structure; not a runtime or independent scientific audit.
