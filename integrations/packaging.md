# Optional declarative bootstrap packaging

**Decision (2026-11-30):** retain selective project-local skill registration as the default. Offer an optional experimental bootstrap-only package at [packaging/agairs-bootstrap](../packaging/agairs-bootstrap/README.md). It exposes one adapter that delegates to the canonical skill, rather than adding all 75 skill descriptions or copying the research methodology. No hooks, scripts, MCP servers, marketplace publication or background execution.

The package requires a separately readable canonical AgAIRS checkout; a plugin cache is not assumed to contain the library. Use the [one-command setup](../README.md#2-start-your-agent-in-the-research-project) or native skill registration as the fallback. Do not enable both bootstrap entry points if that causes duplicate names.

## Documented formats

| Host | Package manifest | Optional local route |
|---|---|---|
| Claude Code | `.claude-plugin/plugin.json` | Load the package directory with `claude --plugin-dir /absolute/path/to/AgAIRS/packaging/agairs-bootstrap`, from the research project. Select its namespaced skill in the menu. |
| Codex | portable `plugin.json` | Add the local package to an authorized local/repo marketplace according to the official packaging guide, then select it in the plugin directory. No marketplace configuration is installed by AgAIRS. |
| Qwen Code | portable `plugin.json` | `qwen extensions link /absolute/path/to/AgAIRS/packaging/agairs-bootstrap` if supported by the installed version; select the extension's namespaced skill. |

These are optional user-run commands or configuration instructions, not actions performed by AgAIRS. Review their scope and approve any user-level installation. Native invocation names depend on the harness namespace; use its skill menu or the canonical Markdown fallback.

## Evidence and limits

Official documentation read on 2026-11-30:

- [Claude Code plugin manifest reference](https://code.claude.com/docs/en/plugins/manifest-reference): separate Claude manifest and default skills directory; component paths must remain inside the package.
- [OpenAI plugin packaging](https://developers.openai.com/plugins/build/plugins): portable root manifest and skills directory, optional local marketplaces.
- [Qwen Code Agent Plugins v1](https://qwenlm.github.io/qwen-code-docs/en/users/extension/agent-plugins/): portable manifest, direct-child skills and local extension link/install commands.

The manifests follow these documented shapes. No agent has installed, loaded or validated the package at runtime. No claim of marketplace availability or universal version support is made. If an installed version does not recognize the format, use the Markdown/CLI fallback. The adapter is not counted as an additional canonical research skill.
