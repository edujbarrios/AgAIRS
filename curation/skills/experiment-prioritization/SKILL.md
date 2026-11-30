---
name: experiment-prioritization
description: "Rank candidate experiments by expected information gain, feasibility, cost and dependency structure; use when choosing the next experiment within an authorized budget."
license: Apache-2.0
metadata:
  family: scientific-research
  version: "0.1.0"
---

# experiment-prioritization

## Activation

Rank candidate experiments by expected information gain, feasibility, cost and dependency structure; use when choosing the next experiment within an authorized budget.

## Method

1. Read hypotheses, prior results and remaining budget; identify unresolved decision and exclude exact repeats unless replication is justified.
2. For each candidate state falsifiable hypothesis, baseline, expected informative outcomes, confounds, rough cost range and required prerequisites.
3. Rank by scientific relevance, ability to discriminate hypotheses, uncertainty reduction and cost; prefer cheap decisive checks over expensive ambiguous runs. Estimates are not measurements.
4. Select a small batch of candidates; reserve budget for independent confirmation and unexpected failures, and document rejected alternatives.
5. After measured outcomes update the ranking; stop when marginal value is low, criteria met or budget exhausted. Never authorize runs solely through ranking.

## Outputs and validation

Ranked candidate table with rationale and budget ranges. Check no test-set tuning, duplicated failures or unapproved execution. Mark unexecuted checks NOT DONE and estimates UNVALIDATED; cite actual project artifacts for measured claims.

## Boundaries

Follow the canonical constitution and project permissions. Preserve original data, record effective configuration, versions and evidence, and obtain authorization before resource-consuming execution or transfers. Resolve the following links from the canonical checkout.

## Related skills

[autonomous-research](../autonomous-research/SKILL.md), [statistical-analysis](../statistical-analysis/SKILL.md), [experiment-tracking](../experiment-tracking/SKILL.md).
