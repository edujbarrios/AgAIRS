# Architecture decisions

Choose inductive biases before model size: CNN for local spatial structure, recurrent/temporal models for sequential state, attention for flexible interactions, message passing for graph structure. Establish a simple baseline. Record shape contracts, parameter count, scaling and ablation. A novel architecture needs gradient/shape checks and independent validation.

## Load next, only as needed

- [neural-architecture-design](../curation/skills/neural-architecture-design/SKILL.md)
- [neural-architecture-search](../curation/skills/neural-architecture-search/SKILL.md)
- [model-debugging](../curation/skills/model-debugging/SKILL.md)

External reading starting point: https://pytorch.org/docs/stable/ (verify installed version and current documentation before using; not a new dependency or verified integration).
