# Advanced Research

This document synthesizes the new evaluation-systems literature and technical reports.

## Recurring themes

- Good agent systems keep traces by default.
- Evaluation must mix benchmark-style coverage with product-specific replay.
- Observability tools are converging on runs, traces, feedback, datasets, and experiment comparison as the core primitives.
- Determinism is partial, so production teams need tolerance bands and repeated-run statistics.

## Competing approaches

### Public benchmark evaluation

Pros:

- standardized comparison
- easy external communication

Cons:

- weak alignment with local product workflows
- easy to optimize narrowly

### Replay-based private evaluation

Pros:

- directly measures real failures
- best for regression protection

Cons:

- requires trace capture and labeling
- can drift if the workload shifts

### Judge-model evaluation

Pros:

- scalable qualitative scoring
- flexible across tasks

Cons:

- itself can be unstable or biased
- can be vulnerable to prompt contamination

## Engineering trade-offs

| Choice | Benefit | Cost | Recommendation |
|---|---|---|---|
| Trace logging | makes failures reproducible | storage and privacy management | implement now |
| Replay datasets | strongest regression signal | curation overhead | implement now |
| Human labels | highest trust on key paths | expensive | use for gold sets |
| LLM judges | fast broad coverage | noisy and attackable | use with calibration |
| Tool observability platforms | faster iteration | integration overhead | adopt early |

## Production recommendations

- Capture prompt, retrieval, tool-call, and output traces together.
- Save failing examples immediately into a replay set.
- Separate deterministic checks from model-judged checks.
- Version prompts, evaluators, datasets, and adapters together.
- Track latency, memory, and correctness in the same experiment run.
- Make every promoted change comparable to a baseline.

## Unresolved research problems

- How to make judge models robust to prompt contamination.
- How to evaluate multi-turn agents with acceptable cost and variance.
- How to compare systems fairly when retrieval corpora change over time.
- How to connect offline replay scores to live production quality.

## Future research directions

- trace-first evaluation for tool-using agents
- memory-aware regression suites
- security plus quality joint scoring
- low-cost deterministic proxies for expensive human judgments

## Applicability to Phi-4-mini

Very high. Smaller local models need stronger system-level evaluation because prompt, retrieval, and memory choices have outsized impact on behavior.

## Applicability to NVIDIA Jetson Orin Nano

High. Much of the value comes from logging, replay, and scoring infrastructure rather than large-scale training, so it fits edge deployment well.
