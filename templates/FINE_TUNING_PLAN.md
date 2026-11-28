# Fine-tuning plan — <base model> → <task>

- Base model: <path / ID + revision, licence, hash>
- Tokenizer/processor and chat template: <…> (verified by decoding a formatted sample: yes/no)
- Method: full | selective layers | progressive unfreezing | LoRA | QLoRA | AdaLoRA | adapters | prompt/prefix tuning | SFT
- Memory estimate and justification: <…>
- Method parameters: <r, alpha, dropout, target modules (verified), quant type, compute dtype; frozen layers>
- Trainable parameters: <count (MEASURED)>
- Data: <version, format, loss masking, max length, packing>
- Hyperparameters: <LR, schedule, warmup, epochs/steps, effective batch, weight decay, clipping>
- Training profile: <…>
- Baseline (base model) evaluation: <metric, artifact>
- Evaluation plan: <validation metrics, forgetting checks, test once>
- Outputs: <adapter path, merged? (re-evaluated?)>
- Budget / stopping criteria: <…>
