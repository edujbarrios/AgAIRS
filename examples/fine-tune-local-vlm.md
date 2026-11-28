# Example: fine-tune a locally stored VLM

**User:** "Fine-tune the VLM in `~/models/my-vlm` on my captioned images in `/data/captions`, within 4 GPU-hours. No downloads."

**Agent process**

1. Activates `vlm-multimodal`, `fine-tuning`, `gpu-memory-optimization`, `training-profiling`.
2. Model intake: reads config and processor files; identifies vision encoder, projector, language model, chat template, visual tokens per image. The model config references custom code → stops and asks the user whether to allow `trust_remote_code`, showing which files would run. Records the decision.
3. Memory estimate shows full fine-tuning would not fit in `<VRAM>`; base weights fit in BF16 only with little headroom → proposes QLoRA if the quantization backend supports this platform, else LoRA with gradient checkpointing.
4. Formats data with the model's chat template; decodes a sample back to text to verify; masks loss to caption tokens.
5. Group-aware split by source image collection; contamination check against the evaluation set.
6. Baseline: evaluates the base model on validation (captioning metrics + qualitative samples).
7. Smoke test: trainable parameter count, memory, loss decreasing.
8. Trains within budget with periodic validation; logs metrics per schema; training curves.
9. Evaluates adapted vs. base on validation under identical settings; test once at the end.
10. Saves adapters + config; records model hash, profile, seeds and versions.

**Report** distinguishes MEASURED results from qualitative observations and states budget used.
