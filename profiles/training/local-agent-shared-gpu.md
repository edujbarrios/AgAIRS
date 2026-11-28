# Strategy: local-agent-shared-gpu

**Primary objective.** Train or profile safely while a local inference server (for example the model behind Qwen Code) uses the same GPU.

**Suitable hardware.** Single workstation GPUs shared between an agent's local model and experiments.
**Suitable workloads.** Any training or evaluation run launched by a locally hosted agent.

## Procedure for the consuming agent

1. **Inspect concurrent usage.** Query per-process GPU memory (e.g. `nvidia-smi` process list on NVIDIA, `rocm-smi` on AMD). Identify the inference server process and its current footprint. Record it in `HARDWARE_PROFILE.md` (*Concurrent resource usage*).
2. **Identify server requirements.** The server's memory can change: loading another model, longer contexts (KV cache) or more parallel requests increase it. Consult the server's own documentation for how its memory is reserved and limited (inference servers commonly pre-allocate a configurable fraction of GPU memory, or keep models loaded for a configurable time). These options were not verified by AgAIRS; read the official documentation of the server in use.
3. **Estimate the experiment's needs.** Analytic estimate, then one measured training step at the target micro-batch with the server running.
4. **Keep a safety margin.** Leave headroom for the server's peak (not its idle footprint) plus allocator fragmentation. There is no universal number; derive it from measurements and record the margin used.
5. **Consider alternatives** when the margin is insufficient: run the agent's model on CPU or another device; run the experiment on another device; use [minimum-vram](minimum-vram.md) techniques; or reduce scope.
6. **Propose scheduling** when sharing is unsafe: e.g. the agent prepares and launches a run, then the user pauses agent activity while it trains; or runs are scheduled when the agent is idle. The user decides.
7. **Avoid unnecessary model reloads** (they cost time and can fragment memory).
8. **Never stop, restart or reconfigure the user's model server without approval.**
9. **Revalidate** training profiles when concurrent usage changes significantly (different model, context length, other GPU tenants).

## Fields

- **Candidate settings:** micro-batch + accumulation; mixed precision; checkpointing; restricting the experiment to a specific device (e.g. `CUDA_VISIBLE_DEVICES`) when several GPUs exist.
- **Compatibility checks:** free memory with the server under typical load; whether the server's memory grows during agent activity.
- **Profiling metrics:** peak allocated and reserved memory of the experiment; server footprint before/after; step time with and without concurrent inference.
- **Trade-offs:** throughput drops when inference and training contend for compute; agent responsiveness drops during training.
- **Scientific implications:** throughput measured under contention is not comparable to measurements without it; record the condition.
- **Failure conditions:** OOM in either process; the agent's model being evicted or crashing; inference latency making the agent unusable.
- **Revalidation conditions:** server model, quantization, context length or concurrency changes; GPU change.
