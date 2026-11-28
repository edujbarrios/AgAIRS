# Use AgAIRS with Qwen Code or a local Qwen model

Qwen Code is an agent harness, while Qwen models provide inference. A local CLI may still use remote inference. For local inference use a compatible model with tool support and an existing configured local provider (such as Ollama or vLLM). A chat model without filesystem/terminal tools can guide research but cannot execute it.

1. Clone AgAIRS separately from your project ([README](../README.md#1-clone-agairs-outside-your-research-project)).
2. Run `qwen` from the research project using an existing Qwen Code installation. Configure the model provider according to official documentation and verify that requests stay within the approved environment.
3. Paste the [setup prompt](../README.md#3-paste-this-setup-prompt-into-the-agent). Record canonical AgAIRS path/revision, provider, model, tool permissions, context limits and hardware.
4. With approval, register selected complete skill folders in `.qwen/skills/<name>/SKILL.md`. Preserve existing skills and instructions, and retain the canonical AgAIRS checkout for cross-references.
5. Ask in natural language or invoke `/dataset-discovery` when registered. Other local harnesses can explicitly read canonical SKILL.md files using the [generic fallback](README.md#generic-fallback-any-agent).

Example: "Read the canonical AgAIRS dataset-discovery and dataset-profiling skills. Inspect /data/images read-only. Do not upload data or use a remote provider. Report sampled versus complete analysis."

## Resource and privacy notes

Local inference may share VRAM with research training; account for concurrent model-server memory before profiling. Do not stop the server or move workloads without permission. If tool use is unreliable, narrow the task or use plan-only mode. Local inference does not itself prevent tool network calls: inspect provider and tool permissions. No new models, packages or servers are required by AgAIRS.

## Verification

Conventions checked against [official Qwen Code Agent Skills](https://qwenlm.github.io/qwen-code-docs/en/users/features/skills/), [configuration](https://qwenlm.github.io/qwen-code-docs/en/users/configuration/settings/) and [Qwen Code repository](https://github.com/QwenLM/qwen-code) on 2026-11-28. No end-to-end AgAIRS execution test has been performed.
