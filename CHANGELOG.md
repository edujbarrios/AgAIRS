# Changelog

All notable changes to AgAIRS are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions follow [Semantic Versioning](https://semver.org/) applied to documentation (major = breaking change to conventions such as skill names or template fields).

## [Unreleased]

### Added (research intelligence and discovery)

- Optional `llms.txt` discovery index and canonical `agairs-bootstrap` skill; 14 additional specialist skills (75 canonical skills total).
- 12 compact research recipes, optional cross-agent memory indexes and evidence-based experiment prioritization.
- Nine technical decision guides, eight proposed evaluation tasks and a common rubric (no results).
- Optional bootstrap-only declarative plugin package for documented Claude Code, Codex and Qwen Code formats; no runtime testing, scripts, hooks or MCP servers.

### Changed (interactive setup)

- Replaced the manual setup prompt with native interactive launch commands for Claude Code, Codex CLI and Qwen Code. Centralized setup behavior in `SETUP.md`, preserved grouped approval for project-local writes, and documented persistent instructions for subsequent sessions.
- Kept a short fallback for IDE, hosted and generic agents. Launch syntax checked against official CLI documentation on 2026-11-30; end-to-end integration remains untested.

### Changed (human and agent onboarding)

- Made the README a compact dual-purpose entry point: plain-text project definition, explicit agent routing, a copyable setup prompt, agent-specific skill invocation and links to the authoritative documentation. Kept visual assets available without placing a large banner before the project definition.
- Aligned the Quickstart setup prompt with the README; retained permission boundaries and detailed platform-specific guidance.

### Added (research intelligence upgrade)

- Research profiles (`profiles/`, 14 profiles plus a declarative index) giving starting skill selections per research objective.
- Research modes (`modes/`: plan, experiment, optimization, autonomous, review) with explicit permission boundaries.
- Context policy (`docs/context-policy.md`) with minimal, standard and deep loading levels and fallbacks for small local models.
- Training optimization strategies (`profiles/training/`), including a profile compatibility checklist and guidance for a local inference server sharing the GPU with training.
- Notebook standard with four execution statuses; scientific visualization standard; experiment-record conventions with a unified metric history schema.
- Packaging assessment (`integrations/packaging.md`): no plugin manifests, for context-efficiency reasons.
- 13 instructional walkthroughs in `examples/` with copyable prompts (three existing examples renamed and rewritten).
- Static visual identity (`assets/logo.svg`, `assets/banner.svg`).
- Static review record `audits/2026-11-28-static-review.md`.

### Changed (research intelligence upgrade)

- Lispyn guidance re-verified against its source and macro catalog at a pinned revision (`5d19e7a`).
- Specialist skill descriptions now state when to activate and where their boundary lies; distillation is owned solely by `knowledge-distillation`.
- `templates/STATE.md` records AgAIRS revision, profile, mode, context level and per-agent environment for cross-agent continuation.
- Integration guide distinguishes harness, model, inference provider, execution environment and hardware; Qwen Code skill discovery facts added.
- README rewritten around value proposition, compatibility, profiles and modes.

### Added (research coverage)

- 21 specialist research skills: advanced training, lifecycle, interpretability, specialist domains and learning methods.
- Qwen Code and local-model guidance based on official skill and provider documentation.

### Added

- Copy-and-paste onboarding for local Codex and Claude Code, explicit skill invocation, generic fallback and Codex Cloud guidance.

### Changed

- Refocused the README on practical research benefits, a short setup, example prompts and curated skill links; moved Windows setup details to the Quickstart.

- Include Markdown in GitHub Linguist language statistics and use Eduardo J. Barrios as the author in citation metadata and documentation.
- Clarified project-local registration, canonical skill references, approval boundaries and non-destructive setup/resume. Codex and Claude Code conventions checked against official documentation; no end-to-end integration test.

## [0.1.0] — 2026-11-28

### Added

- Root documentation: README, SETUP, QUICKSTART, CHEATSHEET, AGENTS, CLAUDE, GEMINI, CONSTITUTION, METHODOLOGY, ARCHITECTURE, STATE, ROADMAP.
- Governance: LICENSE (Apache-2.0), NOTICE, AUTHORS, ATTRIBUTION, CITATION.cff, CONTRIBUTING, CODE_OF_CONDUCT, SECURITY.
- 39 original Agent Skills under `curation/skills/`.
- Always-on rules under `curation/rules/` and curation methodology.
- Research protocols, research templates and declarative examples.
- Specialist role definitions under `agents/`.
- Catalogs of skills, frameworks, tools, model and dataset sources, repositories and references (most external entries pending verification).
- Agent integration notes and Lispyn guidance (based on Lispyn's README).
- Illustrative examples and an audit log stating that no audits have been performed.
