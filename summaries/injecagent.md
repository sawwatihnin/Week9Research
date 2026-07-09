## Paper Information
Title: InjecAgent: Benchmarking Indirect Prompt Injections in Tool-Integrated Large Language Model Agents
Authors: Zewei Yu, Tianlong Chen, Yinheng Li, Yubo Cao, Bolun Li, Kai Liu, Mengnan Du
Year: 2024
Venue: Findings of ACL 2024
DOI / Link: https://arxiv.org/abs/2403.02691

## Core Idea
InjecAgent benchmarks indirect prompt injection attacks against tool-using LLM agents. It emphasizes that agents inherit risk from untrusted content flowing through tools and retrieved context.

## Main Contribution
- Builds a benchmark for indirect prompt injection in tool-using agents.
- Makes attack evaluation more systematic across agent workflows.
- Highlights failure modes specific to tool integration.

## Method
- Constructs attack scenarios around tool-integrated agent tasks.
- Measures how malicious external content alters agent behavior.
- Compares agent robustness across benchmark settings.

## Experimental Evidence
Datasets: Benchmark attack scenarios for tool-integrated agents.
Models: Tool-using large language model agents.
Hardware: Not specified in accessible metadata.
Metrics: Attack success and task degradation metrics.
Results: Shows tool-using agents are vulnerable to indirect prompt injection through external content.

## Limitations
- Benchmark focus may simplify real deployment complexity.
- Accessible metadata does not show the full task inventory.
- Defense coverage is narrower than full production hardening.

## Engineering Takeaways
- Red-team the full tool chain, not only the base model.
- Treat retrieved pages, tool outputs, and documents as hostile by default.
- Add evaluation suites that include adversarial context contamination.

## Relevance
Edge AI: 4/5
Continual Learning: 2/5
Memory Management: 1/5
Context Poisoning / Security: 5/5
Production Readiness: 4/5
