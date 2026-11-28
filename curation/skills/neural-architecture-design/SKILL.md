---
name: neural-architecture-design
description: Designs, implements and validates neural network architectures — architecture selection across MLP, CNN, RNN/LSTM/GRU, transformers, ViT, GNN, MoE, state-space/Mamba-style, autoencoders, diffusion and novel designs; custom layers, attention, activations, losses and optimizers; tensor-shape, forward/backward and gradient-flow verification; parameter, FLOPs and memory estimation; architecture comparison and ablation. Use before training any new or modified network.
license: Apache-2.0
metadata:
  family: neural-architecture-design
  version: "0.1.0"
---

# Neural architecture design

## Activation

Choosing an architecture; implementing a new or modified network; implementing a paper; custom components. Always before the first expensive training run of a new design (Gate G3).

## Selection heuristics

| Data / task | Strong starting points |
|---|---|
| Tabular | gradient boosting first; MLP with normalization and dropout if needed |
| Images, small/medium data | pretrained CNN (ResNet/ConvNeXt-style) or ViT, fine-tuned |
| Images, from scratch | ResNet-style CNN with BatchNorm/GroupNorm |
| Sequences, long context | transformer with efficient attention; state-space models for very long sequences |
| Sequences, small data / streaming | GRU/LSTM, temporal CNN |
| Graphs | message-passing GNN (GCN/GraphSAGE/GAT-style); check over-smoothing with depth |
| Sets / point clouds | permutation-invariant models (DeepSets/PointNet-style) or transformers without positional order |
| Generation | see [generative-modeling](../generative-modeling/SKILL.md) |
| Capacity scaling under compute limits | MoE (watch load balancing and memory of all experts) |

Prefer a known-good baseline architecture before inventing one.

## Designing a novel architecture

Document, in the notebook or a design note:

1. **Motivation:** the inductive bias and why it should help this data.
2. **Tensor transformations:** each block's input → output shapes with named dimensions.
3. **Mathematics:** key equations (see [mathematical-reasoning](../mathematical-reasoning/SKILL.md)).
4. **Complexity:** parameters, FLOPs per sample, activation memory, scaling in sequence/spatial size.
5. **Initialization and normalization** choices.
6. **Validation plan** (below) and **ablations** that isolate the novel component.

## Mandatory validation on small representative inputs

Run these in the research project before full training (illustrative PyTorch):

```python
model = build_model(cfg).to(device)
x, y = next(iter(small_loader))              # real data, tiny batch
out = model(x.to(device))
assert out.shape == expected_shape(cfg, x)   # input/output dimensions
loss = criterion(out, y.to(device))
assert torch.isfinite(loss)
loss.backward()
no_grad = [n for n, p in model.named_parameters() if p.requires_grad and p.grad is None]
assert not no_grad, no_grad                  # gradient flow reaches every trainable parameter
```

Checklist: [references/validation-checklist.md](references/validation-checklist.md). Key items:

- Input/output and intermediate shapes (use hooks or `torchinfo`/`fvcore` if installed).
- Initial loss ≈ expected value (e.g. $\ln C$ for $C$-class cross-entropy with uniform predictions).
- Gradient norms per layer finite and not vanishing/exploding.
- **Overfit a single small batch** to near-zero loss — if it cannot, there is a bug or capacity problem.
- Numerical stability in the intended precision (run the tiny test under autocast too).
- Memory: peak memory for one training step at the target batch size (`torch.cuda.max_memory_allocated`).
- Model–dataset compatibility: channels, sequence lengths, number of classes, masks.
- Expected complexity matches measured parameter count.

## Custom components

- **Layers/attention:** compare with a naive reference implementation on random inputs (`torch.testing.assert_close`); test masking edge cases (all-masked rows).
- **Activations:** check derivative behavior and output range; consider effect on initialization.
- **Losses:** verify on hand-computed examples; check reduction and class weighting; use numerically stable forms.
- **Optimizers:** test on a convex toy problem; verify state dict save/load; compare with a standard optimizer.
- Use `torch.autograd.gradcheck` in float64 for custom autograd functions.

## Architecture comparison and search

Compare at matched budgets (parameters, FLOPs or wall-clock — state which). For NAS, see [hyperparameter-optimization](../hyperparameter-optimization/SKILL.md). For ablations, see [benchmarking-and-ablation](../benchmarking-and-ablation/SKILL.md).

## Visualization

Block diagrams in Markdown/Mermaid in reports; layer summaries tables; for comparison use shared plotting utilities (`plot_architecture_comparison`-style, generated once in the project).

## Failure modes

Silent broadcasting errors; wrong `dim` in softmax/normalization; forgetting `model.eval()` effects (dropout, BatchNorm) in validation; positional encodings that do not extend to longer test sequences; parameters created outside `__init__` and not registered.

## Related skills

mathematical-reasoning, training-stability-debugging, literature-review, gpu-memory-optimization. Protocol: [protocols/architecture-design-and-search.md](../../../protocols/architecture-design-and-search.md).

## Specialist routing

- For novel objectives use the specialist for mathematical and gradient checks. See [custom-loss-functions](../custom-loss-functions/SKILL.md).
- For novel update rules use the specialist for step and state equivalence. See [custom-optimizers](../custom-optimizers/SKILL.md).
