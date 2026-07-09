## Paper Information
Title: InfiniGen: Efficient Generative Inference of Large Language Models with Dynamic Batch Splitting and Swapping
Authors: Mingbao Lin, Bowen Zhang, Yonghan Yang, Zhenyuan Yang, Kun Gai, Chun Jason Xue
Year: 2024
Venue: OSDI 2024
DOI / Link: https://arxiv.org/abs/2401.08671

## Core Idea
InfiniGen improves LLM inference efficiency under memory pressure by combining dynamic batch management and swapping. It targets the mismatch between workload variability and static resource allocation.

## Main Contribution
- Introduces dynamic batch splitting and swapping for generative inference.
- Improves memory utilization under variable serving loads.
- Connects scheduler design with memory pressure handling.

## Method
- Splits batches dynamically when memory pressure rises.
- Swaps state to maintain progress across requests.
- Evaluates throughput and efficiency under generative serving workloads.

## Experimental Evidence
Datasets: Serving workloads; exact benchmark set not fully visible in accessible metadata.
Models: Large language models for generative inference.
Hardware: GPU inference hardware.
Metrics: Throughput, memory efficiency, and serving-related performance.
Results: Reports better efficiency and throughput under constrained memory conditions.

## Limitations
- Centered on datacenter serving rather than strictly on-device execution.
- Accessible metadata does not expose the full experimental matrix.
- Does not address security or continual adaptation.

## Engineering Takeaways
- Dynamic scheduling is a memory-management lever, not just a throughput lever.
- Swapping policies can be worthwhile when edge memory is bursty or shared.
- Runtime pressure handling should be benchmarked under mixed request lengths.

## Relevance
Edge AI: 4/5
Continual Learning: 1/5
Memory Management: 5/5
Context Poisoning / Security: 1/5
Production Readiness: 4/5
