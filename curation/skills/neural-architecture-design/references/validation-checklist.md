# Architecture validation checklist

Record results in the experiment log. Each item: PASS / FAIL / N/A, with evidence.

## Static

- [ ] Parameter count computed (`sum(p.numel() for p in model.parameters())`) and compared with the design estimate.
- [ ] Trainable vs. frozen parameter counts as intended.
- [ ] All submodules registered (`nn.ModuleList`/`nn.ModuleDict`, not Python lists).
- [ ] FLOPs estimated (analytically or with an installed counter); method recorded.

## Forward

- [ ] Output shape correct for batch size 1 and for the target batch size.
- [ ] Variable-length inputs and masks handled; fully padded sequences do not produce NaN.
- [ ] Output range plausible (logits not huge at init).
- [ ] Train vs. eval mode differences intended.
- [ ] Deterministic forward in eval mode for fixed input (where expected).

## Loss and backward

- [ ] Initial loss close to the theoretical value for random predictions.
- [ ] Loss finite in FP32 and in the intended mixed-precision mode.
- [ ] Every trainable parameter receives a gradient.
- [ ] Per-layer gradient norms logged; none NaN/Inf; ratio between largest and smallest documented.
- [ ] Custom autograd functions pass `gradcheck` in float64.

## Learning

- [ ] Single-batch overfit reaches near-zero training loss.
- [ ] Learning-rate sanity sweep on a few hundred steps shows a usable range.
- [ ] Short run on real data: loss decreases; no early divergence.

## Resources

- [ ] Peak allocated and reserved memory for one train step at target batch size.
- [ ] Step time measured after warm-up (excluding compilation).
- [ ] Data loader not the bottleneck (compare step time with synthetic data).

## Compatibility

- [ ] Input channels / vocabulary / number of classes match the dataset.
- [ ] Checkpoint save → load → identical outputs.
- [ ] Works on the target device and precision.
