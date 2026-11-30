# STATE.md — <project name>

> Read this first in every session. Update it before ending meaningful work. The Journal is append-only.

## Current research objective
<one sentence: what decision this research informs>

## Current research stage
<e.g. data profiling | design | profiling | experiments | evaluation | reporting>

## AgAIRS configuration
- Canonical AgAIRS checkout: <absolute path readable in the agent's environment>
- AgAIRS revision: <commit>
- Skill registration: <links | copies (refresh manually) | Markdown fallback>
- Active research profile: <profile name, e.g. computer-vision>
- Current research mode: <plan | experiment | optimization | autonomous | review>
- Context loading level: <minimal | standard | deep>

## Agent environment (record per agent that works on this project)
| Agent (harness) | Model (if known) | Inference (local provider / hosted) | Execution environment | Tools available | Last session |
|---|---|---|---|---|---|

## Authorized locations
- Datasets: <paths/URIs, read-only?>
- Models: <paths/URIs>
- Write scope: <project path>

## Checkpoint locations
<paths; which run each belongs to>

## Authorization and budget
- Data access: <roots, read-only?>
- Network: <none | allowed for X>
- Installs/downloads: <not allowed | allowed for X>
- Compute budget: <GPU-hours, wall-clock, max runs, cost ceiling>
- Autonomous mode: <not authorized | authorized with limits …>

## Selected skills
<list of activated AgAIRS skills>

## Available datasets
| Name | Location | Version/fingerprint | Card | Notes |
|---|---|---|---|---|

## Available models
| Name | Location / ID + revision | Licence | Notes |
|---|---|---|---|

## Hardware resources
See `configs/hardware/HARDWARE_PROFILE.md` (last inspected: <date>).

## Validated training profiles
| Profile | Status (validated/unvalidated) | Workload class | Revalidate if |
|---|---|---|---|

## Reusable utilities
See `REUSABLE_UTILITIES.md`. Key modules: <…>

## Existing macros
<none | list with MACRO_DESIGN references>

## Visualization conventions
`VISUALIZATION_STYLE.md` version <…>

## Completed experiments
| ID | Hypothesis | Result (evidence label) | Artifact |
|---|---|---|---|

## Failed or inconclusive experiments
| ID | What happened | Lesson | Artifact |
|---|---|---|---|

## Research decisions
See `DECISIONS.md`. Latest: <…>

## Known limitations
<…>

## Remaining hypotheses
<…>

## Artifact locations
<checkpoints, results, figures, reports>

## Optional research memory
<Links to RESEARCH_MEMORY.md, FAILED_APPROACHES.md, BEST_CONFIGURATIONS.md and NEXT_EXPERIMENTS.md if useful; retain authoritative logs and existing utility registry.>

## Pending work
<…>

## Next actions
1. <…>

## Harness-specific notes
| Agent | Note |
|---|---|

## Journal (append-only)
Never edit or delete earlier entries; add corrections as new entries. Never overwrite experimental evidence.
- <YYYY-MM-DD> <agent/model> — <what was done; mode; where recorded>

## Continuing with another agent
A new agent (Claude Code, Codex, Qwen Code or other) reads this file, the latest journal entries and the files it references — not the whole history — and adds its own row under *Agent environment*. Private agent memory is never the only record.
