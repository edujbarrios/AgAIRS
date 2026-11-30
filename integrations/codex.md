# Use AgAIRS with Codex

AgAIRS contains Markdown skills, not a Codex plugin or executable application. Use an existing Codex installation or environment. Official conventions checked on 2026-11-28 against [OpenAI's skills documentation](https://developers.openai.com/codex/skills/). No AgAIRS end-to-end integration test has been performed.

## Local Codex CLI or IDE

1. Clone AgAIRS outside your research project (see the [README](../README.md#1-clone-agairs-outside-your-research-project)).
2. From the research project root, run `codex "Follow the AgAIRS setup instructions in $HOME/tools/AgAIRS/SETUP.md for this project."` to start an interactive session with the setup instruction supplied. See the [CLI reference](https://developers.openai.com/codex/cli/reference) (launch syntax checked 2026-11-30).
3. Approve the proposed project-local configuration. If using the IDE instead, use the [short fallback request](../QUICKSTART.md#without-a-cli).
4. The project should have an `AGENTS.md` pointing to the canonical AgAIRS checkout and selected skills under `.agents/skills/<name>/SKILL.md`. Keep existing project instructions.
5. In a fresh session if needed, type `/skills` to browse or type `$` and select a skill. Example: `$dataset-discovery Inspect /data/images read-only.` You can also ask in natural language and let Codex match the skill description.

## Manual registration (optional)

If you prefer to register a skill yourself, the following POSIX commands illustrate a single skill from the project root. Run them only in your own research project. Set the path to your actual checkout.

```bash
AGAIRS_HOME="$HOME/tools/AgAIRS"
mkdir -p .agents/skills
ln -s "$AGAIRS_HOME/curation/skills/dataset-discovery" .agents/skills/dataset-discovery
```

Do not run the link command if the destination already exists. Codex documents support for symlinked skill directories. If the link is not readable in your environment, use a complete folder copy (without overwriting existing skills) or the Markdown fallback. On Windows use a permitted directory junction or copy. Preserve the canonical checkout and project pointer: relative links to protocols and sibling skills resolve there. Do not copy only SKILL.md.

For a new task, have Codex read the [skill index](../catalog/skills.tsv) and register only relevant additional skills, or ask it to read their canonical paths directly.

## Codex Cloud

A hosted Codex task runs in its configured environment. A checkout, GPU or private dataset on your local computer is not automatically available there.

1. Select the **research repository**, not the AgAIRS repository, in Codex Cloud.
2. Ensure AgAIRS documentation is readable in that environment: use an authorized checkout at a known revision, or a complete documentation snapshot inside the research repository (with attribution and license). If network access is unavailable, the snapshot must already be present. Do not commit local-only absolute symlinks or private datasets.
3. Use the [short fallback request](../QUICKSTART.md#without-a-cli) with that actual path. Record the revision and register relevant project-local skills or use the Markdown fallback.
4. If the hosted environment lacks a GPU, datasets or execution permissions, ask it to plan or prepare notebooks without claiming execution. Use local Codex or an authorized compute environment for actual private-data training.

No GitHub Actions, scheduled tasks or paid compute are required by AgAIRS. The agent's own usage limits still apply.

## Profiles, modes and continuation

- Select a starting skill set: `Use the llm-research profile in plan mode.` ([profiles/](../profiles/README.md), [modes/](../modes/README.md))
- Qwen Code also reads `.agents/skills/`, so one project registration can serve both Codex and Qwen Code (see [qwen-code.md](qwen-code.md)).
- Continue later, or from another agent: `Read STATE.md and continue.`

## Troubleshooting

- Skill missing from the selector? Check the project directory, exact folder name and readable SKILL.md; restart Codex if discovery has not refreshed.
- A link points outside the sandbox? Use an approved accessible checkout/snapshot or the [generic fallback](README.md#generic-fallback-any-agent); never bypass permissions.
- References missing? Resolve them from the canonical AgAIRS checkout, not the installed discovery folder.
- A skill name collides? Keep existing user skills and explicitly read the intended AgAIRS file.

Official reference: [OpenAI — Build skills](https://developers.openai.com/codex/skills/) and [Codex Cloud](https://developers.openai.com/codex/cloud/). Note (2026-11-28): the skills URL now redirects to a different documentation host; the conventions above have not been re-checked since the redirect.
