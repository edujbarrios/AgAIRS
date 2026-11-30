# Fine-tune a VLM

> Fine-tune my local VLM on image-text pairs with QLoRA if compatible; propose the plan and ask before running.

**Profile:** [vlm-research](../profiles/vlm-research.md) · **Suggested mode:** [experiment](../modes/experiment.md)

**Inputs:** Local model and processor; authorized image/text paths; split and budget.

**Select skills as needed:** [vlm-multimodal](../curation/skills/vlm-multimodal/SKILL.md), [model-inspection](../curation/skills/model-inspection/SKILL.md), [data-pipelines](../curation/skills/data-pipelines/SKILL.md), [fine-tuning](../curation/skills/fine-tuning/SKILL.md), [gpu-memory-optimization](../curation/skills/gpu-memory-optimization/SKILL.md), [model-evaluation](../curation/skills/model-evaluation/SKILL.md).

**Route:** Check image-text alignment and source groups; inspect processor/template; choose trainable modules; validate multimodal batching and masks; compare base and tuned model.

**Protocols:** [fine-tuning.md](../protocols/fine-tuning.md), [llm-vlm-multimodal-research.md](../protocols/llm-vlm-multimodal-research.md).

**Expected artifacts:** Pair manifest, config, notebook, checkpoint and evaluation.

**Completion checks:** Held-out image sources; correct visual tokens and response masks; actual reload evidence.

A recipe is a task-level routing card, not a permission grant or executable workflow. Read canonical instructions, select the smallest skill set, and obtain approval before writes or execution where required. Report unexecuted checks as NOT DONE.
