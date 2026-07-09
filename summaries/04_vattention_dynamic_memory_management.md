## Paper Information

**Title:** vAttention: Dynamic Memory Management for Serving LLMs without PagedAttention  
**Authors:** Ramya Prabhu, Ajay Nayak, Jayashree Mohan, Ramachandran Ramjee, Ashish Panwar  
**Year:** 2025  
**Venue:** ASPLOS 2025  
**DOI / Link:** https://arxiv.org/abs/2405.04437  

## Core Idea

vAttention keeps the KV cache contiguous in virtual memory while still allocating physical memory dynamically. It aims to preserve memory efficiency without the kernel complexity introduced by PagedAttention.

## Main Contribution

- Proposes a dynamic memory manager that avoids PagedAttention-specific overheads.
- Uses CUDA virtual memory management to decouple virtual and physical allocation.
- Improves portability across attention kernels.

## Method

- Retains contiguous virtual KV layout.
- Allocates physical memory on demand with CUDA virtual memory APIs.
- Adds LLM-specific optimizations to address CUDA virtual memory limitations.

## Experimental Evidence

**Datasets:** Serving workloads; exact datasets are not specified in the accessible abstract.  
**Models:** LLM serving systems using FlashAttention and FlashInfer kernels.  
**Hardware:** Not specified in the accessible abstract.  
**Metrics:** Throughput and serving efficiency.  
**Results:** The abstract reports up to 1.23x throughput improvement over PagedAttention-based kernels.  

## Limitations

- The work focuses on serving memory, not model learning or adapter updates.
- The accessible abstract does not expose hardware and workload tables.
- CUDA virtual memory assumptions may not transfer uniformly across all edge runtimes.

## Engineering Takeaways

- Prefer portable memory managers when deployment simplicity matters.
- Contiguous virtual layouts can reduce downstream kernel complexity.
- For Jetson-class systems, simpler memory plumbing may be worth more than maximal datacenter throughput.

## Relevance

**Edge AI:** 4/5  
**Continual Learning:** 1/5  
**Memory Management:** 5/5  
**Context Poisoning / Security:** 1/5  
**Production Readiness:** 4/5  

This is one of the strongest memory-management papers for a practical edge serving design. It is especially relevant when implementation complexity is a limiting factor.
