# Research memory and cross-agent handoff

Use a compact index over existing project records, not a second database. Small tasks need only STATE.md. For longer research, use the optional templates below in the user's project.

| Record | Authority |
|---|---|
| STATE.md | current objective, permissions, stage and pointers |
| HYPOTHESES.md | hypothesis status and decision rule |
| EXPERIMENT_LOG.md | immutable run history, including failures |
| DECISIONS.md | decisions and rationale |
| configs/training/ and EXPERIMENT_COMPARISON.md | compatible profiles and best observed results |
| REUSABLE_UTILITIES.md | shared functions and macros |
| [RESEARCH_MEMORY.md](../templates/RESEARCH_MEMORY.md) | optional compact evidence index |
| [FAILED_APPROACHES.md](../templates/FAILED_APPROACHES.md) | optional failure index, not a replacement for logs |
| [BEST_CONFIGURATIONS.md](../templates/BEST_CONFIGURATIONS.md) | optional pointer index to measured configurations |
| [NEXT_EXPERIMENTS.md](../templates/NEXT_EXPERIMENTS.md) | optional ranked candidate queue |

Do not create parallel hypothesis or utility registries. Do not store secrets, raw private examples or unauthorized paths in shared records. Avoid copying entire logs into memory.

## Session handoff

1. Read project STATE.md, latest journal and applicable memory entries; confirm environment and permissions.
2. Reopen the source artifacts for any decision that depends on a measurement. Check revision, dataset/split, hardware and applicability; mark stale or missing evidence.
3. Record new evidence in its authoritative file. Summarize durable findings with a source path/run ID and evidence label.
4. Update candidate queue, record rejected ideas and exact repeats, and preserve the prior journal.
5. Before transferring to Claude Code, Codex, Qwen Code or another agent, record the next action, blockers, budget remaining and links to the smallest useful context. Changing agents does not transfer authorization to new environments or providers.

Use [research-memory-management](../curation/skills/research-memory-management/SKILL.md) when handoff or consolidation is the task. Use [experiment-prioritization](../curation/skills/experiment-prioritization/SKILL.md) for ranking future experiments. A memory entry is not proof of a scientific claim.
