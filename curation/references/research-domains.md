# Research domains — starting points

AgAIRS is not limited to the domains with dedicated skills. For each domain below: typical baselines, pitfalls, and which skills to combine. For anything not listed, use [literature-review](../skills/literature-review/SKILL.md) and [neural-architecture-design](../skills/neural-architecture-design/SKILL.md).

| Domain | Starting points | Key pitfalls | Combine with |
|---|---|---|---|
| Regression / classification (tabular) | linear models, gradient boosting | leakage, imbalance | classical-ml |
| Clustering | k-means, GMM, HDBSCAN | no ground truth; scale sensitivity | classical-ml, statistical-analysis |
| Anomaly detection | isolation forest, autoencoder reconstruction | contamination assumptions; label scarcity | classical-ml, generative-modeling |
| Ensembles | bagging, boosting, stacking, seed ensembles | stacking leakage (use out-of-fold predictions) | classical-ml |
| MLP / ANN | normalized inputs, ReLU/GELU, dropout | over-parameterization on tabular data | neural-architecture-design |
| CNN | ResNet-style, ConvNeXt-style | augmentation validity | computer-vision |
| RNN / LSTM / GRU | stacked GRU/LSTM, gradient clipping | vanishing gradients; long sequences | neural-architecture-design |
| Autoencoders / VAEs | conv or MLP encoders | posterior collapse | generative-modeling |
| GANs | DCGAN-style baselines, spectral norm | instability, mode collapse | generative-modeling |
| Transformers / ViT | pre-norm transformer; pretrained ViT | data hunger without pretraining | neural-architecture-design, computer-vision |
| Graph neural networks | GCN, GraphSAGE, GAT | over-smoothing; transductive leakage | graph-neural-networks, dataset-splitting-and-versioning |
| Mixture-of-Experts | top-k routing with load-balancing loss | expert collapse; memory of all experts | neural-architecture-design, distributed-training |
| State-space models / Mamba-style | published reference implementations | custom kernels may require specific hardware/builds | neural-architecture-design, literature-review |
| Diffusion | DDPM/DDIM-style, latent diffusion | evaluation (FID at fixed N); compute | generative-modeling |
| LLM | pretrained decoder models | contamination; template mismatch | llm-research, fine-tuning |
| VLM / multimodal | frozen vision encoder + LM | chat template; visual token memory | vlm-multimodal |
| Audio | log-mel + CNN/transformer; pretrained speech encoders | sample-rate mismatch; speaker leakage | audio-and-speech, dataset-splitting-and-versioning |
| Video | frame sampling + 2D/3D CNN or video transformer | decode cost; near-duplicate frames | video-understanding, pytorch-dataloader-optimization |
| Reinforcement learning | PPO, SAC, DQN | seed variance | reinforcement-learning |
| Time-series forecasting | seasonal naive, ARIMA/ETS, gradient boosting with lags, then deep models | temporal leakage; scale-dependent metrics | time-series-research, dataset-splitting-and-versioning |
| Scientific ML | domain-informed features, surrogate models | units; extrapolation | scientific-machine-learning, mathematical-reasoning |
| Physics-informed neural networks | PDE residual losses + boundary terms | loss balancing; stiff problems | physics-informed-networks, training-stability-debugging |
| Federated learning | FedAvg baseline | non-IID clients; privacy claims require formal analysis | distributed-training, research-security |
| Continual learning | replay, regularization (EWC-style) | evaluation protocol (task-incremental vs. class-incremental) | continual-learning, model-evaluation |
| Meta-learning | MAML-style, prototypical networks | episode construction leakage | dataset-splitting-and-versioning |
| Evolutionary computation / neuroevolution | CMA-ES, genetic algorithms | evaluation budget accounting | hyperparameter-optimization |
| Neural architecture search | random search baseline, evolutionary, weight sharing | ranking correlation; unfair budgets | neural-architecture-search, hyperparameter-optimization |
| Mechanistic interpretability | probing, activation patching, attribution | validating methods on known circuits | mechanistic-interpretability, llm-research |
| Explainable AI | permutation importance, SHAP, integrated gradients | explanations ≠ causation; baseline choice | model-evaluation |
| Model compression | quantization, pruning, distillation | speedup depends on kernels | model-compression |
