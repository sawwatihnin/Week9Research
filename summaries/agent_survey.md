## Paper Information
Title: A Survey on Large Language Model based Autonomous Agents
Authors: Lei Wang, Qiang Liu, Huijie Wang, Yi Liu, Yikai Zhang, Shuo Yu, Zhihao Zhang, Zheyi Yao, Tuo Zhang, Haosen Zhang, Mingxi Zhang, et al.
Year: 2024
Venue: Reported as Frontiers of Computer Science in accessible indexing; primary publisher page not independently verified during collection
DOI / Link: https://arxiv.org/abs/2308.11432

## Core Idea
This survey organizes the design space for LLM-based autonomous agents, including memory, planning, action, and feedback loops. It is useful as a systems framing paper for agent memory and continual improvement architecture.

## Main Contribution
- Synthesizes agent architectures around memory, planning, and tool use.
- Provides a useful map of feedback and adaptation mechanisms.
- Helps connect research strands that are otherwise scattered across agent papers.

## Method
- Surveys representative autonomous-agent systems.
- Organizes prior work by capability and architecture component.
- Highlights open challenges around memory and reliability.

## Experimental Evidence
Datasets: Not applicable; survey paper.
Models: Reviews LLM-agent systems rather than one model family.
Hardware: Not applicable.
Metrics: Not applicable.
Results: Summarizes system patterns and open challenges rather than reporting a new benchmark.

## Limitations
- Survey rather than a new experimental paper.
- Venue verification was not completed from a primary publisher page during collection.
- Broad coverage means lower depth on any single subsystem.

## Engineering Takeaways
- Agent memory needs an explicit write, retrieve, and eviction policy.
- Continual improvement loops should be separated from inference-time memory.
- Architecture surveys are useful for design framing, but implementation papers still need follow-up.

## Relevance
Edge AI: 3/5
Continual Learning: 3/5
Memory Management: 4/5
Context Poisoning / Security: 2/5
Production Readiness: 3/5
