# Advanced Research

This document synthesizes the new continual-learning literature rather than repeating paper-level notes.

## Recurring themes

- PEFT is now the default update mechanism for realistic edge systems.
- Quantization and PEFT are converging into the practical fine-tuning path for small local deployments.
- Model merging is becoming a serious alternative to sequential continual updates when teams need to combine specialized capabilities.
- Classic forgetting-control methods remain useful as design principles but are rarely sufficient on their own for modern LLM pipelines.

## Competing approaches

### Scheduled PEFT refreshes

Pros:

- easier rollback
- easier versioning
- lower memory footprint
- safer to evaluate offline

Cons:

- adaptation is delayed
- requires data curation and deployment orchestration

### Online continual updates

Pros:

- rapid personalization
- potentially fast domain adaptation

Cons:

- catastrophic forgetting
- validation difficulty
- unstable compute and memory cost on device

### Model merging

Pros:

- avoids repeated destructive overwrite of a single checkpoint
- can combine task-specific gains from multiple branches

Cons:

- interference is still common
- merge quality depends heavily on weight conflict handling

## Engineering trade-offs

| Choice | Benefit | Cost | Edge Implication |
|---|---|---|---|
| LoRA / IA3 / AdaLoRA | lowest operational complexity | modest quality ceiling | best default for Jetson-side experimentation |
| QLoRA | better fit for low-memory training | quantization complexity | best path if updates must happen on limited GPU memory |
| DPO over RLHF | simpler optimization stack | narrower alignment signal | better fit for small reproducible update loops |
| Model merging | cheap combination of branches | merge conflicts and validation burden | useful for offline release engineering, not for live learning |
| EWC / SI / LwF | explicit forgetting mitigation | limited evidence on modern LLM stacks | use as conceptual guidance, not the primary product plan |

## Production recommendations

- Keep the base Phi-4-mini checkpoint frozen by default.
- Store adaptation demand first as data, failures, and retrieval updates.
- Run adapter training off-device or on a larger host, then deploy signed artifacts to Jetson.
- Prefer QLoRA or LoRA-class updates over full fine-tuning.
- Use model merging only after replay evaluation proves the merge preserves the desired capabilities.
- Treat preference optimization as a post-training release step, not as a background process on the edge node.

## Unresolved research problems

- How to make quantization-aware continual updates stable across many refresh cycles.
- How to evaluate forgetting in agentic workflows rather than only task benchmarks.
- How to merge adapters or checkpoints without hidden regressions in tool use or safety.
- How to personalize local models without creating unreviewable drift.

## Future research directions

- adapter composition with routing
- replay datasets that include tool traces and memory writes
- continual-learning benchmarks that include edge latency and power budgets
- hybrid update pipelines that combine retrieval, adapters, and merge-time validation

## Applicability to Phi-4-mini

High. Phi-4-mini is small enough that PEFT is attractive, but still large enough that uncontrolled local updates will be expensive to validate. The literature strongly supports frozen-base plus bounded adapter releases.

## Applicability to NVIDIA Jetson Orin Nano

Moderate to high if the training step is mostly offloaded. Jetson is well suited to inference, retrieval, local memory management, and evaluation replay, but less suited to unrestricted continual training loops.
