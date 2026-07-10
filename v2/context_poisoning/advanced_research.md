# Advanced Research

This document synthesizes the new context-poisoning and jailbreak literature.

## Recurring themes

- The main failure is untrusted content crossing into trusted control channels.
- Retrieval systems are now a first-class attack surface, not just a convenience layer.
- Evaluation harnesses can be poisoned by the same context they are meant to score.
- Long context increases attack persistence because malicious content survives farther into later reasoning steps.

## Competing approaches

### Prompt-only defenses

Pros:

- cheap to deploy
- easy to iterate

Cons:

- fragile
- hard to verify
- often bypassed by indirect or multi-step attacks

### Structured isolation and validation

Pros:

- easier to reason about
- stronger at trust-boundary enforcement
- compatible with tool calling and typed outputs

Cons:

- requires application-layer engineering
- may reduce flexibility in prototypes

### Retrieval-time defenses

Pros:

- attack blocked before generation
- protects RAG and memory layers directly

Cons:

- requires ingestion controls, provenance, and anomaly scoring
- still vulnerable if ranking logic is weak

## Engineering trade-offs

| Choice | Benefit | Cost | Recommendation |
|---|---|---|---|
| XML or channel separation | strong boundary clarity | medium prompt/tool refactor | implement now |
| Pydantic or typed tool validation | strong output discipline | schema maintenance | implement now |
| Corpus curation and provenance | reduces poisoning risk early | ingestion ops cost | implement now |
| Long-context carryover | convenience | major attack persistence risk | minimize |
| Automatic self-healing prompts | low effort | weak assurance | do not rely on this alone |

## Production recommendations

- Treat every external document, tool return, and memory record as untrusted by default.
- Separate instructions from retrieved data structurally, not only rhetorically.
- Add content provenance fields to retrieval results and memory entries.
- Run adversarial replay tests for prompt injection, retrieval poisoning, and jailbreak prompts before each release.
- Validate tool arguments and tool outputs with schemas.
- Keep security evaluation traces so attacks remain replayable.

## Unresolved research problems

- How to evaluate security for long-horizon agent loops rather than single prompts.
- How to detect stealthy poisoned knowledge that remains semantically relevant.
- How to isolate tool-augmented reasoning without crippling capability.
- How to prevent memory systems from becoming persistent attack carriers.

## Future research directions

- security-aware memory pruning
- retriever-specific poisoning defenses
- typed prompt compartmentalization frameworks
- continuous red-team replay against production traces

## Applicability to Phi-4-mini

Very high. Smaller local models are not immune to context attacks, and may be easier to steer once untrusted instructions enter the prompt.

## Applicability to NVIDIA Jetson Orin Nano

High. The main defenses are application- and retrieval-layer controls, which are more practical on Jetson than heavyweight model retraining defenses.
