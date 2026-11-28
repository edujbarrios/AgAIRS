---
name: generative-modeling
description: Guides research on generative models — autoencoders and VAEs, GANs, normalizing flows, diffusion and flow-matching models, and autoregressive generators — including objectives, sampling, training stability and generative evaluation metrics. Use when the goal is to generate or model the distribution of images, audio, molecules, time series or other data.
license: Apache-2.0
metadata:
  family: generative-modeling
  version: "0.1.0"
---

# Generative modeling

## Activation

Training or evaluating models whose output is new samples or likelihoods.

## Family overview

| Family | Objective | Practical notes |
|---|---|---|
| Autoencoder | reconstruction | representation learning; not a generative model without a prior |
| VAE | ELBO = reconstruction − KL | posterior collapse (KL annealing, free bits); blurry samples with Gaussian likelihood |
| GAN | adversarial min-max | instability, mode collapse; spectral norm, gradient penalties, TTUR; track both losses and sample quality |
| Normalizing flow | exact likelihood | invertibility and Jacobian cost constrain architecture |
| Diffusion | denoising score matching / noise prediction | noise schedule, parameterization (ε, x0, v), sampler and number of steps, classifier-free guidance; EMA weights commonly used for sampling |
| Flow matching | regress a velocity field | simulation-free training; sampler choice matters |
| Autoregressive | next-token likelihood | exact likelihood; sequential sampling cost |

## Method

1. Define what "good" means: fidelity, diversity, likelihood, conditional accuracy, downstream utility.
2. Start from a reference implementation's hyperparameters for the chosen family and data scale.
3. Log losses *and* periodic fixed-seed sample grids (same noise each time) to judge progress visually.
4. Keep EMA weights if used; evaluate both if unclear.
5. Evaluate with multiple metrics and record sampler settings (steps, guidance scale, seed).

## Evaluation

- Images: FID / KID with a fixed feature extractor implementation and fixed sample counts (FID is biased at small N — compare only at equal N); precision/recall for generative models; CLIP-based scores for text-to-image alignment (with caveats).
- Likelihood models: NLL in bits per dimension.
- Domain-specific validity (e.g. molecule validity/novelty/uniqueness).
- Memorization checks: nearest neighbors of samples in the training set.

## Failure modes

Comparing FID computed with different implementations or sample sizes; cherry-picked samples; ignoring memorization; GAN discriminator overpowering the generator.

## Related skills

neural-architecture-design, training-stability-debugging, model-evaluation, scientific-visualization.
