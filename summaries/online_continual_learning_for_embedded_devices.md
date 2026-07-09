## Paper Information
Title: Online Continual Learning for Embedded Devices
Authors: Alejandro Carta, Lorenzo Pellegrini, Vincenzo Lomonaco, Davide Bacciu
Year: 2022
Venue: CoLLAs 2022
DOI / Link: https://arxiv.org/abs/2206.00766

## Core Idea
This paper studies how to run online continual learning directly on embedded devices instead of offloading adaptation to the cloud. The focus is practical feasibility under strict compute and memory limits.

## Main Contribution
- Brings online continual learning into an embedded-device setting.
- Frames OCL as a resource-constrained systems problem, not only an algorithm problem.
- Provides a concrete baseline for on-device adaptation tradeoffs.

## Method
- Evaluates continual learning workflows under embedded constraints.
- Emphasizes bounded memory and incremental updates.
- Uses task sequences suited to continual adaptation.

## Experimental Evidence
Datasets: Not fully detailed in accessible metadata.
Models: Embedded-device continual learning models; exact list not fully visible in accessible metadata.
Hardware: Embedded devices.
Metrics: Continual learning performance and resource-related tradeoffs.
Results: Shows OCL can be executed on embedded targets, with clear performance-versus-resource tradeoffs.

## Limitations
- Accessible metadata does not expose the full experiment table.
- Embedded setting may not transfer directly to modern SLM stacks.
- Focus is broader OCL rather than language-specific continual learning.

## Engineering Takeaways
- Start from memory and compute ceilings before choosing a CL method.
- Prefer incremental update schemes that can degrade gracefully under tight budgets.
- Treat embedded adaptation as a systems co-design problem.

## Relevance
Edge AI: 5/5
Continual Learning: 5/5
Memory Management: 3/5
Context Poisoning / Security: 1/5
Production Readiness: 3/5
