## Paper Information

**Title:** Efficient Memory Management for Large Language Model Serving with PagedAttention  
**Authors:** Woosuk Kwon, Zhuohan Li, Siyuan Zhuang, Ying Sheng, Lianmin Zheng, Cody Hao Yu, Joseph E. Gonzalez, Hao Zhang, Ion Stoica  
**Year:** 2023  
**Venue:** SOSP 2023  
**DOI / Link:** https://doi.org/10.1145/3600006.3613165  

## Core Idea

PagedAttention treats the KV cache like a virtual-memory system, reducing fragmentation and duplication during LLM serving. The design turns memory waste into a first-class systems problem.

## Main Contribution

- Introduces PagedAttention for KV-cache paging.
- Builds vLLM on top of the paging abstraction.
- Shows substantial throughput gains at the same latency level.

## Method

- Splits KV cache into fixed-size blocks.
- Maps logical blocks to physical memory dynamically.
- Supports flexible sharing of KV cache within and across requests.

## Experimental Evidence

**Datasets:** Serving traces and workload evaluations; individual datasets are not specified in the accessible abstract.  
**Models:** Popular LLMs served through vLLM.  
**Hardware:** Not specified in the accessible abstract.  
**Metrics:** Throughput, latency, and memory efficiency.  
**Results:** The abstract reports 2-4x throughput improvements at the same latency compared with prior systems.  

## Limitations

- The design targets high-throughput serving rather than edge-device training.
- Implementation complexity may be high for a small custom runtime.
- The accessible source does not list all hardware details.

## Engineering Takeaways

- KV-cache allocation policy is a core runtime design decision.
- Memory fragmentation can block scaling before model quality becomes the bottleneck.
- A Phi-4-mini runtime should track cache growth explicitly instead of treating it as hidden framework behavior.

## Relevance

**Edge AI:** 4/5  
**Continual Learning:** 1/5  
**Memory Management:** 5/5  
**Context Poisoning / Security:** 1/5  
**Production Readiness:** 5/5  

This is a foundational memory-management paper for agent serving. Even if the full implementation is too heavy for Jetson, the abstraction is directly useful.
