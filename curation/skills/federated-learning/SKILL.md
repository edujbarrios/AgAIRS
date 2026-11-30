---
name: federated-learning
description: "Design federated research across isolated clients with explicit client partition, aggregation, communication and privacy assumptions."
license: Apache-2.0
metadata:
  family: distributed-learning
  version: "0.1.0"
---

# federated-learning

## Activation

Design federated research across isolated clients with explicit client partition, aggregation, communication and privacy assumptions.

## Method

1. Define client boundaries, data ownership, non-IID distributions and participation policy; never centralize client data without authorization.
2. Establish local-only and FedAvg baselines, central reference only if allowed; define client sampling, local steps, weights and round budget.
3. Simulate or execute only in authorized environment; track client failures, stragglers, communication bytes and aggregation semantics.
4. Evaluate client-weighted and macro client metrics, held-out clients and fairness/variance as relevant; match budgets.
5. Document threat model and privacy mechanisms separately; federated learning alone does not guarantee privacy or security.

## Outputs and validation

Client partition manifest, aggregation protocol and metrics. Verify isolation, no unauthorized data transfer and no unsupported privacy claims. Mark unexecuted checks NOT DONE and estimates UNVALIDATED; cite actual project artifacts for measured claims.

## Boundaries

Follow the canonical constitution and project permissions. Preserve original data, record effective configuration, versions and evidence, and obtain authorization before resource-consuming execution or transfers. Resolve the following links from the canonical checkout.

## Related skills

[distributed-training](../distributed-training/SKILL.md), [research-security](../research-security/SKILL.md), [statistical-analysis](../statistical-analysis/SKILL.md).
