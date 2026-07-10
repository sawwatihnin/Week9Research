# Advanced Research

This document synthesizes the new memory-management literature for edge agents.

## Recurring themes

- Long-term agent memory and runtime inference memory should be designed separately.
- Retrieval-backed semantic memory scales better than simply extending context length.
- Reflection and self-feedback become useful only when the resulting traces are compressed and selectively retained.
- Runtime memory control is now a deployment concern, not only a model-internals concern.

## Competing approaches

### Large context windows

Pros:

- easy to prototype
- minimal extra infrastructure

Cons:

- high KV-cache cost
- higher latency
- larger attack surface
- poor persistence discipline

### Retrieval and layered memory

Pros:

- explicit write and eviction policy
- easier provenance control
- better fit for edge storage than for edge VRAM

Cons:

- more moving parts
- retrieval quality becomes part of system correctness

### Reflection-heavy agents

Pros:

- can improve planning quality and recovery
- can capture durable behavioral lessons

Cons:

- can create noisy, unverified memory
- adds latency and storage overhead

## Engineering trade-offs

| Choice | Benefit | Cost | Recommendation |
|---|---|---|---|
| SQLite episodic log | deterministic local persistence | limited semantic recall | strong default |
| Vector store memory | better semantic recall | extra ops and poisoning risk | add later if corpus grows |
| Reflection memory | improved repair signals | needs pruning and verification | keep short and outcome-linked |
| Infinite-context methods | reduced retrieval complexity | still expensive for Jetson-class hardware | avoid as the main memory strategy |
| KV-cache optimizers | better local throughput | kernel/runtime complexity | useful when long sessions matter |

## Production recommendations

- Cap working memory aggressively.
- Store event traces, corrections, and tool outcomes in SQLite first.
- Summarize episodic traces before long-term retention.
- Keep semantic memory curated and retrievable by provenance.
- Use reflection only when it produces structured state or testable hypotheses.
- Track token budget, cache pressure, and retrieval hit rate in the same telemetry layer.

## Unresolved research problems

- How to score memory usefulness over long product lifetimes.
- How to prune memory without deleting rare but important lessons.
- How to validate reflection-derived memories before they affect behavior.
- How to combine graph memory with lightweight local storage on small devices.

## Future research directions

- outcome-aware memory pruning
- graph-augmented retrieval for semantic memory
- compact episodic schemas for agent traces
- joint scheduling of retrieval, summary generation, and cache budget

## Applicability to Phi-4-mini

High. Small models benefit disproportionately from good memory systems because they cannot absorb every new pattern through weights alone.

## Applicability to NVIDIA Jetson Orin Nano

High if the design favors storage and retrieval over large live context. Jetson can handle local databases and targeted retrieval more comfortably than very large persistent context windows.
