## Paper Information
Title: StruQ: Defending Against Prompt Injection with Structured Queries
Authors: Yupei Liu, Yupei Chen, Ran Wang, Yihan Wang, Jing Zhang, Yu Yu
Year: 2025
Venue: USENIX Security 2025
DOI / Link: https://arxiv.org/abs/2402.06363

## Core Idea
StruQ defends against prompt injection by separating trusted instructions from untrusted user or retrieved content using structured queries. The key idea is interface-level separation rather than purely behavioral prompting.

## Main Contribution
- Proposes a structured-query defense against prompt injection.
- Makes trust boundaries explicit at the prompt interface.
- Shows practical defense value without relying only on model obedience.

## Method
- Encodes instructions and data in distinct structured fields.
- Restricts how untrusted content can influence control flow.
- Evaluates attack resilience under prompt-injection settings.

## Experimental Evidence
Datasets: Prompt-injection evaluation tasks.
Models: Large language models under structured prompting.
Hardware: Not specified in accessible metadata.
Metrics: Attack success and defense effectiveness metrics.
Results: Reports improved robustness versus less-structured prompting baselines.

## Limitations
- Requires application-level interface changes.
- May not neutralize all multi-step or tool-mediated attacks.
- Accessible metadata does not expose all ablation details.

## Engineering Takeaways
- Separate control instructions from retrieved text at the schema level.
- Defense should begin before model inference, not only after it.
- Security boundaries are easier to maintain when encoded structurally.

## Relevance
Edge AI: 4/5
Continual Learning: 1/5
Memory Management: 1/5
Context Poisoning / Security: 5/5
Production Readiness: 5/5
