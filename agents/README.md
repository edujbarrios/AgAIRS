# Specialist role definitions

Optional, reusable role descriptions. A single agent can adopt any role (e.g. "act as Statistical Reviewer before reporting"). Multi-agent infrastructure is never required, and AgAIRS launches no agents.

Each file has a small frontmatter block (`name`, `description`) so harnesses that support subagent definitions can adapt it in the **research project**; verify your harness's required fields before doing so.

| Role | Primary skills |
|---|---|
| [Research Director](research-director.md) | research-orchestration, autonomous-research |
| [Scientific Researcher](scientific-researcher.md) | literature-review, mathematical-reasoning |
| [Data Scientist](data-scientist.md) | dataset-profiling, classical-ml, statistical-analysis |
| [Dataset Engineer](dataset-engineer.md) | dataset-discovery, data-pipelines, dataset-splitting-and-versioning |
| [Annotation Specialist](annotation-specialist.md) | dataset-annotation |
| [Machine Learning Researcher](machine-learning-researcher.md) | classical-ml, hyperparameter-optimization |
| [Deep Learning Researcher](deep-learning-researcher.md) | training-stability-debugging, computer-vision, generative-modeling |
| [Neural Architecture Researcher](neural-architecture-researcher.md) | neural-architecture-design |
| [LLM Specialist](llm-specialist.md) | llm-research, post-training-alignment |
| [VLM Specialist](vlm-specialist.md) | vlm-multimodal |
| [Multimodal Specialist](multimodal-specialist.md) | vlm-multimodal, data-pipelines |
| [Fine-Tuning Specialist](fine-tuning-specialist.md) | fine-tuning, post-training-alignment |
| [PyTorch Optimization Specialist](pytorch-optimization-specialist.md) | training-profiling, pytorch-precision-and-backends, pytorch-dataloader-optimization |
| [GPU and Computing Specialist](gpu-and-computing-specialist.md) | hardware-environments, gpu-memory-optimization, distributed-training |
| [Notebook Specialist](notebook-specialist.md) | research-notebooks |
| [Research Code Reusability Specialist](research-code-reusability-specialist.md) | reusable-research-code, research-macros |
| [Scientific Visualization Specialist](scientific-visualization-specialist.md) | scientific-visualization, training-curves |
| [Statistical Reviewer](statistical-reviewer.md) | statistical-analysis, experiment-comparison |
| [Benchmarking Specialist](benchmarking-specialist.md) | benchmarking-and-ablation, model-evaluation |
| [Reproducibility Reviewer](reproducibility-reviewer.md) | reproducibility |
| [Security Reviewer](security-reviewer.md) | research-security |

All roles are bound by [CONSTITUTION.md](../CONSTITUTION.md).
