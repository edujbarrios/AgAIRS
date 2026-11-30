---
name: autonomous-research
description: Governs bounded, multi-iteration autonomous research where the agent proposes, runs, evaluates and refines experiments with minimal supervision. Use only when the user explicitly authorizes autonomous experimentation with a stated budget; defines the hypothesize-to-refine loop, budgets, stopping criteria, keep/discard rules and logging. Not for single experiments.
license: Apache-2.0
metadata:
  family: scientific-research
  version: "0.1.0"
---

# Autonomous research

## Activation

The user explicitly asks the agent to iterate on its own (e.g. "improve validation F1 for the next 6 GPU-hours"). Without explicit authorization and a budget, do not activate; propose a plan instead.

## Preconditions

- Written authorization: scope (which files may change), compute budget, wall-clock, max experiments, cost ceiling, allowed actions (network, downloads).
- A fixed evaluation contract (metric, validation split, number of seeds). The **test set is excluded** from the loop.
- A baseline run with its metric recorded.
- A validated or explicitly UNVALIDATED training profile.
- Execution capability (terminal, GPU if needed). If absent, stop and report.

## The loop

**Hypothesize → Design → Implement → Validate → Optimize → Execute → Evaluate → Visualize → Compare → Document → Refine**

1. **Hypothesize:** use [experiment-prioritization](../experiment-prioritization/SKILL.md) to rank ideas by expected information value, cost, uncertainty and prerequisites; check prior failures and reserve confirmation budget. Write the selected idea in `HYPOTHESES.md`; estimates are not measured evidence.
2. **Design:** what changes, what stays fixed, success threshold.
3. **Implement:** minimal change, reusing project utilities. Commit or snapshot code revision.
4. **Validate:** tiny-batch shape/gradient/loss check.
5. **Optimize:** only if the change alters the workload class (e.g. memory); otherwise reuse the profile.
6. **Execute:** run under the per-run budget.
7. **Evaluate:** on the validation split only, same seeds/protocol as the baseline.
8. **Visualize:** standard training curves.
9. **Compare:** against the current best with the agreed decision rule.
10. **Document:** append to `EXPERIMENT_LOG.md` — including failures and discarded ideas.
11. **Refine:** keep (new best) or discard (revert only the agent's authorized changes; preserve evidence and user work); update hypotheses and candidate queue. Consolidate durable findings using [research-memory-management](../research-memory-management/SKILL.md) when needed.

## Comparability

A fixed per-run budget (steps, tokens, or wall-clock) makes runs comparable regardless of the change. A wall-clock budget — the design used by [karpathy/autoresearch](https://github.com/karpathy/autoresearch) with a fixed 5-minute training window — rewards changes that are faster on *this* hardware; results then do not transfer across hardware. Choose and record the budget type.

## Stopping criteria (all recorded before starting)

- Maximum experiments; maximum training time; maximum wall-clock; maximum GPU usage; maximum cost.
- Maximum consecutive failures (crashes, NaNs, OOMs).
- Target metric reached.
- Insufficient improvement: no gain ≥ δ over the last *k* experiments.
- User cancellation (check for it between runs).

## Keep/discard rule

Keep only if improvement exceeds the predefined threshold (and, where seeds are cheap, holds over ≥2 seeds). Small single-seed gains are noise until confirmed. Periodically re-run the current best to detect drift.

## Prohibitions

- No unrestricted loops; no self-extension of budget.
- No modification of evaluation code, data splits or metrics during the loop.
- No downloads, installs or network use beyond authorization.
- AgAIRS never contains a loop implementation; the agent follows this protocol in the user's project.

## Outputs

`EXPERIMENT_LOG.md`, updated `HYPOTHESES.md`, `EXPERIMENT_COMPARISON.md`, final summary with best configuration, all attempts, budget used and confirmation status on the held-out test set (run **once**, if authorized).

## Failure modes

Overfitting the validation set through many iterations (mitigate: confirm on fresh seeds or a second validation split); silently changing the evaluation; budget overrun from long compilation or data preprocessing not counted.

## Related skills

research-orchestration, hyperparameter-optimization, experiment-comparison, training-profiling. Protocol: [protocols/autonomous-research.md](../../../protocols/autonomous-research.md).
