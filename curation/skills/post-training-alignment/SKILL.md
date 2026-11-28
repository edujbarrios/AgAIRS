---
name: post-training-alignment
description: Guides post-training of language and vision-language models after or alongside SFT — preference optimization (DPO, ORPO and related), reinforcement learning from human or AI feedback (PPO with reward models, GRPO with verifiable or model rewards), and reward modeling. Use when optimizing model behavior from preferences or rewards. For training a student from a teacher model use knowledge-distillation; for supervised adaptation (SFT, LoRA) use fine-tuning.
license: Apache-2.0
metadata:
  family: post-training
  version: "0.1.0"
---

# Post-training and alignment

## Activation

Preference data, reward models, RLHF/RLAIF, GRPO-style training with verifiable rewards. Teacher–student distillation is owned by [knowledge-distillation](../knowledge-distillation/SKILL.md).

## Method overview

| Method | Needs | Notes |
|---|---|---|
| SFT | demonstrations | usually the first stage; see [fine-tuning](../fine-tuning/SKILL.md) |
| DPO | (prompt, chosen, rejected) pairs + reference model | `beta` controls deviation from reference; sensitive to data quality and length bias |
| ORPO | preference pairs; no separate reference model | combines SFT and odds-ratio preference term |
| Reward modeling | preference pairs | evaluate reward-model accuracy on held-out pairs before using it |
| PPO (RLHF) | policy, reference, reward model, value model | memory-heavy; KL penalty to reference; monitor KL, reward, response length |
| GRPO | prompts + reward function (verifiable or model-based) | group-relative advantages, no value model; reward design is critical |
| Distillation | teacher model outputs | see [knowledge-distillation](../knowledge-distillation/SKILL.md) |

Framework (optional): TRL provides trainers for several of these; verify the installed version's trainer names and arguments.

## Method

1. Start from a validated SFT checkpoint (or document why not).
2. Prepare data with provenance (human vs. model-generated preferences); deduplicate; separate evaluation prompts.
3. Define evaluation before training: task metrics, win-rate vs. reference with a fixed judge and position-bias control, safety/regression checks.
4. Short pilot runs; monitor reward, KL to reference, response length, entropy, and qualitative samples.
5. Watch for **reward hacking** (reward ↑ while quality ↓), length exploitation, mode collapse.
6. Compare against the SFT baseline on the same evaluation.

## Failure modes

Using the evaluation judge as the training reward; reference model mismatch (tokenizer/template); KL explosion; length bias inflating win rates; evaluating on prompts seen in preference data.

## Related skills

fine-tuning, llm-research, reinforcement-learning, model-evaluation, gpu-memory-optimization.
