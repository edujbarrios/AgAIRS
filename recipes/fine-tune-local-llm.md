# Fine-tune a local LLM

> Inspect my local LLM and instruction data; plan SFT or LoRA with a bounded GPU budget; ask before execution.

**Profile:** [llm-research](../profiles/llm-research.md) · **Suggested mode:** [experiment](../modes/experiment.md)

**Inputs:** Local checkpoint, tokenizer/template, authorized data, budget.

**Select skills as needed:** [model-inspection](../curation/skills/model-inspection/SKILL.md), [llm-research](../curation/skills/llm-research/SKILL.md), [fine-tuning](../curation/skills/fine-tuning/SKILL.md), [gpu-memory-optimization](../curation/skills/gpu-memory-optimization/SKILL.md), [model-evaluation](../curation/skills/model-evaluation/SKILL.md).

**Route:** Inspect checkpoint safely; split and format; measure base baseline; select FT method; validate masks and trainable parameters; evaluate target and retention.

**Protocols:** [fine-tuning.md](../protocols/fine-tuning.md), [llm-vlm-multimodal-research.md](../protocols/llm-vlm-multimodal-research.md).

**Expected artifacts:** Fine-tuning plan, checkpoint manifest, metric history and model card.

**Completion checks:** Correct template and loss masks; no leakage; adapters reload with correct base.

A recipe is a task-level routing card, not a permission grant or executable workflow. Read canonical instructions, select the smallest skill set, and obtain approval before writes or execution where required. Report unexecuted checks as NOT DONE.
