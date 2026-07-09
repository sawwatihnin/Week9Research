## Paper Information

**Title:** Online Continual Learning for Embedded Devices  
**Authors:** Tyler L. Hayes, Christopher Kanan  
**Year:** 2022  
**Venue:** Conference on Lifelong Learning Agents (CoLLAs 2022)  
**DOI / Link:** https://arxiv.org/abs/2203.10681  

## Core Idea

The paper studies whether online continual learning can run directly on embedded devices under tight memory and compute constraints. It treats continual learning as a systems problem as much as a modeling problem.

## Main Contribution

- Defines practical criteria for real-time on-device continual learning.
- Evaluates several online continual learning methods with mobile neural networks.
- Measures performance together with memory and compute costs, not only accuracy.

## Method

- Benchmarks online continual learning methods in an embedded setting.
- Uses mobile neural networks and non-stationary data streams.
- Compares task performance, memory use, compute needs, and out-of-domain generalization.

## Experimental Evidence

**Datasets:** Not specified in the accessible abstract.  
**Models:** Mobile neural networks.  
**Hardware:** Embedded devices.  
**Metrics:** Performance, memory usage, compute requirements, and out-of-domain generalization.  
**Results:** The paper reports that on-device online continual learning is feasible, but the tradeoffs are strongly constrained by memory and compute budgets.  

## Limitations

- The accessible source does not list the full benchmark table.
- The paper focuses on embedded continual learning broadly, not specifically on SLMs.
- Human approval loops are not part of the method.

## Engineering Takeaways

- Budget memory and update latency before choosing a continual learning algorithm.
- Replay or rehearsal should be sized explicitly for the device, not left implicit.
- Edge continual learning needs a systems acceptance test, not just an accuracy test.

## Relevance

**Edge AI:** 5/5  
**Continual Learning:** 5/5  
**Memory Management:** 3/5  
**Context Poisoning / Security:** 1/5  
**Production Readiness:** 3/5  

This is the most directly relevant paper for edge-side continual improvement. It does not solve the full Phi-4-mini problem, but it gives the right systems framing.
