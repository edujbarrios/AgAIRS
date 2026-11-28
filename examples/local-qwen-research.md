# Example: research with Qwen Code and a local model

> Instructional walkthrough. No real runs or results.

**Objective.** Use Qwen Code with a locally hosted model to inspect a private dataset and plan an experiment, while keeping prompts and data on the machine and leaving GPU memory for training.

```text
Use minimal context and plan mode. Read the canonical AgAIRS dataset-discovery
and dataset-profiling skills from ~/tools/AgAIRS. Inspect /data/images read-only.
Do not upload data or use a remote provider. Before proposing any training, check
how much GPU memory the local model server is using and record it.
```

| | |
|---|---|
| Profile · mode | dataset-intelligence · plan (minimal context) |
| Skills | `dataset-discovery`, `dataset-profiling`, `hardware-environments` |
| Permissions | read data; read-only hardware inspection; no network; no training in this session |

**Stages.** Record the five layers in `STATE.md` (Qwen Code harness, model name, local provider, workstation, GPU) → name skills explicitly rather than relying on automatic selection → metadata inventory and sampled profiling → inspect concurrent GPU usage and record it in `HARDWARE_PROFILE.md` → write a stage summary to `STATE.md` → end the session.

**Artifacts.** Manifest and profiling notes; hardware profile with concurrent usage; stage summary.

**Resources.** The local model's memory can grow with context length and parallel requests; follow [local-agent-shared-gpu](../profiles/training/local-agent-shared-gpu.md) before any training.

**Validation criteria.** Every number cites an artifact; malformed tool calls are caught and retried or handed to the user.

**Failure modes.** Assuming local inference because the CLI is local; small context dropping the authorization rules (they are never dropped — reload them); stopping the model server without permission.

**Follow-up prompts.**

```text
Read STATE.md and continue with plan mode: propose a baseline and a budget.
Tool calls keep failing — give me the commands and I will run them.
```
