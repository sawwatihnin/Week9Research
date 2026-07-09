## Paper Information
Title: Efficient Memory Management for Large Language Model Serving with PagedAttention
Authors: Woosuk Kwon, Zhuohan Li, Siyuan Zhuang, Ying Sheng, Lianmin Zheng, Joseph E. Gonzalez, Hao Zhang, Ion Stoica
Year: 2023
Venue: SOSP 2023
DOI / Link: https://doi.org/10.1145/3600006.3613165

## Core Idea
PagedAttention applies virtual-memory-inspired paging to KV-cache management for LLM serving. The paper shows that memory fragmentation and over-reservation are major bottlenecks for practical deployment.

## Main Contribution
- Introduces PagedAttention for non-contiguous KV-cache allocation.
- Reduces memory waste during LLM serving.
- Enables higher throughput under the same GPU memory budget.

## Method
- Maps KV-cache handling onto a paged memory abstraction.
- Decouples logical sequence layout from physical memory placement.
- Evaluates serving efficiency under real request workloads.

## Experimental Evidence
Datasets: Serving workloads rather than a single benchmark dataset.
Models: Large language models served through vLLM-style infrastructure.
Hardware: GPU serving hardware.
Metrics: Throughput, memory efficiency, serving utilization, latency-related serving metrics.
Results: Reports large throughput gains and substantially lower KV-cache waste versus conventional allocation.

## Limitations
- Focus is serving-time memory management rather than learning-time adaptation.
- Results target datacenter-style serving more than ultra-small edge devices.
- Integration depth may be high for minimal runtimes.

## Engineering Takeaways
- Memory layout decisions can dominate agent serving cost.
- KV-cache management should be treated as a runtime subsystem.
- Fragmentation-aware allocation is worth prioritizing before model changes.

## Relevance
Edge AI: 4/5
Continual Learning: 1/5
Memory Management: 5/5
Context Poisoning / Security: 1/5
Production Readiness: 5/5
