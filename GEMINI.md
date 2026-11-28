# GEMINI.md — Gemini CLI notes for AgAIRS

Gemini CLI reads `GEMINI.md` context files. The canonical instructions for all agents are in [AGENTS.md](AGENTS.md): read it now and follow it. This file only adds Gemini CLI specifics.

- **Single source of truth.** Rather than duplicating content here, users may configure Gemini CLI to also load `AGENTS.md` as a context file (via its settings for context file names). Verify the exact setting name in current Gemini CLI documentation.
- **Skills.** Treat `curation/skills/*/SKILL.md` as on-demand references: consult [catalog/skills.tsv](catalog/skills.tsv), then read only the skills that match the task. If your Gemini CLI version supports Agent Skills or extensions natively, follow its documented install location; AgAIRS has not verified a native Gemini integration (status: pending in [integrations/README.md](integrations/README.md)).
- **Shared state.** Read and update the research project's `STATE.md`; do not keep research state only in Gemini-specific memory.
- **Permissions.** Ask before training, downloads, installs or network use, as required by [CONSTITUTION.md](CONSTITUTION.md).
