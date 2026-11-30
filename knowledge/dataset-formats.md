# Dataset formats and provenance

Identify format from headers and metadata, not filename alone. Inspect schema and pairing before loading; use streaming/lazy access for large archives and arrays. Preserve source paths read-only; record sample coverage, split provenance and unsafe serialization risks. Delegate actual format-specific handling to existing skills.

## Load next, only as needed

- [dataset-discovery](../curation/skills/dataset-discovery/SKILL.md)
- [dataset-profiling](../curation/skills/dataset-profiling/SKILL.md)
- [data-pipelines](../curation/skills/data-pipelines/SKILL.md)
- [dataset-splitting-and-versioning](../curation/skills/dataset-splitting-and-versioning/SKILL.md)

External reading starting point: https://huggingface.co/docs/datasets/ (verify installed version and current documentation before using; not a new dependency or verified integration).
