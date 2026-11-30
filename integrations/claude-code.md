# Use AgAIRS with Claude Code

AgAIRS does not require a Claude Code plugin, MCP server or runtime. It uses documentation and native skill folders. Official conventions checked on 2026-11-28 against [Claude Code skills documentation](https://code.claude.com/docs/en/skills). No AgAIRS end-to-end integration test has been performed.

## Local Claude Code

1. Clone AgAIRS outside the research project (see the [README](../README.md#1-clone-agairs-outside-your-research-project)).
2. From the research project root, run `claude "Follow the AgAIRS setup instructions in $HOME/tools/AgAIRS/SETUP.md for this project."` to start an interactive session with the setup instruction supplied. See the [CLI reference](https://code.claude.com/docs/en/cli-reference) (launch syntax checked 2026-11-30).
3. Approve the proposed project-local configuration. For a non-terminal interface use the [short fallback request](../QUICKSTART.md#without-a-cli).
4. The project should have a `CLAUDE.md` entry point importing its `AGENTS.md` (for example `@AGENTS.md`), which points to the canonical AgAIRS checkout. Preserve any existing project instructions. Selected skills live in `.claude/skills/<name>/SKILL.md`.
5. Type `/` to find registered commands, or explicitly request `/dataset-discovery Inspect /data/images read-only.` Claude may also select a skill based on its description. Start a fresh session if skills are not visible.

## Manual registration (optional)

From the research project root, use the actual AgAIRS checkout path. The example copies one complete skill directory; do not run it if the destination already exists.

```bash
AGAIRS_HOME="$HOME/tools/AgAIRS"
mkdir -p .claude/skills
cp -R "$AGAIRS_HOME/curation/skills/dataset-discovery" .claude/skills/dataset-discovery
```

A directory link may also be used if your Claude Code version and environment can read it. On Windows use an authorized directory copy or junction. Do not copy only SKILL.md. Keep the canonical checkout accessible for sibling skills and repository-relative protocol/template links. Copies must be refreshed deliberately after reviewing updates.

Register only selected skills or ask Claude to read the canonical file directly. Use the [skill index](../catalog/skills.tsv) to find more.

## Hosted Claude Code

A remote session does not automatically read your local skill directory or datasets. Make the complete AgAIRS documentation available in its authorized workspace (an approved checkout or pinned documentation snapshot, retaining attribution). Use project-local registration or the [generic fallback](README.md#generic-fallback-any-agent). Never upload private data just for setup.

## Profiles, modes and continuation

- Select a starting skill set: `Use the computer-vision research profile.` ([profiles/](../profiles/README.md))
- Choose the approach: `Switch to review mode.` ([modes/](../modes/README.md)) — modes never grant permissions.
- Continue later, or from another agent: `Read STATE.md and continue.`
- Plugin packaging is intentionally not used; see [packaging.md](packaging.md).

## Troubleshooting

- Skill not in the slash menu? Check that the folder and SKILL.md are readable from the project root. Restart the session if necessary.
- Does a different skill with the same name run? Invoke the canonical AgAIRS file explicitly; do not replace the user's existing skills.
- Cross-references fail? Resolve them from the canonical AgAIRS tree.
- Permission prompt? Approve only the specific requested operation if authorized. Do not disable protections.

Official reference: [Claude Code — Extend Claude with skills](https://code.claude.com/docs/en/skills).
