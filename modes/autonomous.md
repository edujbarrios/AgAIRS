# Autonomous research mode

**Purpose.** Let the agent formulate hypotheses, select and implement experiments, validate, execute, evaluate, compare and refine — iteratively, with minimal supervision.

This mode is a **methodology the consuming agent follows**, not an executable automation system. AgAIRS contains no loop implementation.

**Never inferred.** Autonomous mode starts only when the user explicitly asks for it and the following are recorded (see [resource-budget example](../templates/declarative/resource-budget.example.yaml)):

| Limit | Example field |
|---|---|
| Maximum experiments | `max_experiments` |
| Maximum wall-clock time | `max_wall_clock_hours` |
| Maximum GPU-hours | `max_gpu_hours` |
| Maximum financial cost | `max_cost` |
| Maximum consecutive failures | `max_consecutive_failures` |
| Target performance | `stopping.target_metric` |
| Minimum meaningful improvement | `stopping.insufficient_improvement` |
| User cancellation | an agreed signal, checked between iterations |

Also required: frozen evaluation contract (metric, validation split, seeds), measured baseline, allowed change scope, and execution capability.

**Procedure.** Follow the [autonomous-research skill](../curation/skills/autonomous-research/SKILL.md) and [protocol](../protocols/autonomous-research.md).

**Not allowed.** Extending budgets; changing evaluation code, splits or metrics during the loop; touching the test set before the end; new downloads, installs or network use beyond authorization.

**Stops when** any limit or stopping criterion triggers. The final report lists every attempt, kept and discarded, and the budget consumed.
