---
name: reinforcement-learning
description: Guides reinforcement learning research — environment setup, algorithm selection (DQN-family, PPO, SAC, TD3, model-based, offline RL), reward design, exploration, vectorized environments, seeds and evaluation protocols with confidence intervals across runs. Use for sequential decision-making tasks with environments or logged interaction data; for RL-based LLM alignment use post-training-alignment.
license: Apache-2.0
metadata:
  family: reinforcement-learning
  version: "0.1.0"
---

# Reinforcement learning

## Activation

Agents interacting with environments (Gymnasium-style or custom), offline RL from logs, bandits.

## Algorithm selection

| Setting | Starting points |
|---|---|
| Discrete actions, cheap simulation | DQN variants, PPO |
| Continuous control | SAC, TD3, PPO |
| Sample-expensive environment | off-policy (SAC/TD3), model-based methods |
| Fixed dataset only | offline RL (e.g. CQL/IQL-style), behavior cloning baseline |
| Single-step decisions | contextual bandits |

Use a well-tested implementation (e.g. Stable-Baselines3, CleanRL-style references) as a baseline before custom algorithms.

## Method

1. Verify the environment: observation/action spaces, reward range, termination vs. truncation, determinism under seed.
2. Random-policy and simple heuristic baselines.
3. Normalize observations/rewards where appropriate; record wrappers.
4. Log episodic return, episode length, entropy, value loss, KL (for PPO), and environment steps (the x-axis should usually be environment steps, not updates).
5. Evaluate with a separate evaluation environment, deterministic policy where appropriate, fixed number of episodes.

## Evaluation rigor

RL results are high-variance. Use ≥5 seeds where feasible (more for claims), report interquartile mean or mean with bootstrap CIs, and show learning curves with variability bands. See Agarwal et al. (2021), *Deep Reinforcement Learning at the Edge of the Statistical Precipice* (NeurIPS).

## Failure modes

Reward hacking; mishandling truncation as termination in bootstrapping; evaluation on training environment seeds only; comparing at different numbers of environment steps.

## Related skills

statistical-analysis, training-curves, experiment-comparison, post-training-alignment.
