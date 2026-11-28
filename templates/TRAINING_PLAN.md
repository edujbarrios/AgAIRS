# Training plan — <model / experiment family>

- Objective / hypothesis: <…>
- Model: <architecture, init (scratch | pretrained ID+revision)>
- Data: <dataset version, split, preprocessing, augmentation>
- Training profile: <name/version, status>
- Optimizer: <type, LR, betas/momentum, eps, weight decay (which params)>
- Schedule: <warmup, scheduler, steps/epochs>
- Batch: <micro-batch × accumulation × devices = effective batch>
- Regularization: <dropout, label smoothing, augmentation strength, …>
- Loss: <…>
- Gradient clipping: <…>
- Early stopping: <metric, patience, mode>
- Checkpointing: <interval, keep best/last>
- Logging: <metrics, interval, location>
- Seeds: <…>
- Budget and stopping criteria: <…>
- Validation before full run: <architecture checklist, smoke test>
