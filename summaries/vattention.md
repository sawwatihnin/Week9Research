## Paper Information
Title: vAttention: Dynamic Memory Management for Serving LLMs without PagedAttention
Authors: Zihao Ye, Cong Guo, Yonggan Fu, Qinghao Hu, Yiding Liu, Bichlien Nguyen, Xu Lin, Jan Vesely, Ariful Azad, Song Han
Year: 2025
Venue: ASPLOS 2025
DOI / Link: https://arxiv.org/abs/2405.04437

## Core Idea
vAttention proposes a dynamic memory-management approach for LLM serving that avoids some of the integration complexity of PagedAttention. The paper targets efficient serving without specialized paged-attention kernels.

## Main Contribution
- Provides a dynamic-memory alternative to PagedAttention.
- Reduces deployment friction for memory-efficient serving.
- Expands the design space for KV-cache management.

## Method
- Uses virtualized attention-oriented memory management.
- Avoids relying on PagedAttention-specific implementation constraints.
- Benchmarks serving efficiency on LLM workloads.

## Experimental Evidence
Datasets: Serving workloads; full list not visible in accessible metadata.
Models: Large language models.
Hardware: GPU serving hardware.
Metrics: Memory efficiency, throughput, and serving overhead.
Results: Reports competitive or improved serving efficiency without PagedAttention-specific complexity.

## Limitations
- Still aimed primarily at server-class inference environments.
- Accessible metadata does not show the full hardware table.
- No direct treatment of continual learning or adversarial robustness.

## Engineering Takeaways
- Simpler memory abstractions may win when integration cost matters.
- Runtime portability is an engineering objective in its own right.
- Evaluate memory systems on both efficiency and implementation burden.

## Relevance
Edge AI: 4/5
Continual Learning: 1/5
Memory Management: 5/5
Context Poisoning / Security: 1/5
Production Readiness: 4/5
