# Mathematical foundations — formula sheet

Compact reference for the consuming agent. Verify any formula that matters for a result.

## Stable primitives

- **Log-sum-exp:** $\log\sum_i e^{x_i} = m + \log\sum_i e^{x_i - m}$, with $m = \max_i x_i$.
- **Softmax:** $\mathrm{softmax}(x)_i = e^{x_i - m} / \sum_j e^{x_j - m}$.
- **Cross-entropy from logits:** $\mathcal{L} = -x_y + \mathrm{LSE}(x)$. Use `F.cross_entropy(logits, target)` rather than `log(softmax(...))`.
- **Binary cross-entropy from logits:** use `F.binary_cross_entropy_with_logits`.
- **Gradient of softmax-CE w.r.t. logits:** $\partial \mathcal{L}/\partial x = \mathrm{softmax}(x) - e_y$.

## Information theory

- Entropy $H(p) = -\sum p \log p$; cross-entropy $H(p,q) = -\sum p \log q$; $\mathrm{KL}(p\|q) = H(p,q) - H(p)$, non-negative, asymmetric.
- Perplexity $= \exp(\text{mean token NLL in nats})$. Bits per byte $= (\text{total NLL in nats}) / (\ln 2 \cdot \text{number of bytes})$ — independent of tokenizer.

## Attention

- Scaled dot-product: $\mathrm{softmax}(QK^\top/\sqrt{d_k} + M)V$, $Q \in \mathbb{R}^{T\times d_k}$.
- Naive cost per head: $O(T^2 d_k)$ time, $O(T^2)$ memory for the score matrix. Memory-efficient kernels avoid materializing the $T \times T$ matrix but keep $O(T^2)$ compute.

## FLOPs and parameters (rules of thumb)

- Linear $d_{in} \to d_{out}$: parameters $d_{in} d_{out} + d_{out}$; forward ≈ $2 \cdot d_{in} d_{out}$ FLOPs per token/sample.
- Conv2d: parameters $C_{out} (C_{in}/g) k_h k_w$ (+ bias); forward ≈ $2 \cdot H_{out} W_{out} C_{out} (C_{in}/g) k_h k_w$.
- Training ≈ 3× forward FLOPs (forward + backward ≈ 2× forward).
- Dense decoder-only transformer, $N$ non-embedding parameters, $D$ tokens: training compute ≈ $6ND$ FLOPs (approximation; excludes attention-score terms that grow with sequence length).

## Memory (training, per parameter, rough)

| Item | Bytes per parameter |
|---|---|
| fp32 weights | 4 |
| fp32 gradients | 4 |
| Adam/AdamW state (2 fp32 moments) | 8 |
| Mixed precision with fp32 master weights | add a 2-byte half copy |

Activations depend on batch, sequence/spatial size and architecture and often dominate; measure them.

## Gradient checking

Use float64, tiny inputs, and `torch.autograd.gradcheck(fn, inputs, eps=1e-6, atol=1e-4)`. Non-differentiable points (ReLU at 0, max ties) cause spurious failures; perturb inputs away from them.

## Numerical precision

| Format | Exponent bits | Mantissa bits | Notes |
|---|---|---|---|
| FP32 | 8 | 23 | baseline |
| TF32 | 8 | 10 | matmul internal format on supporting NVIDIA GPUs |
| BF16 | 8 | 7 | FP32 range, low precision; usually no loss scaling needed |
| FP16 | 5 | 10 | narrow range; needs loss scaling for training |
