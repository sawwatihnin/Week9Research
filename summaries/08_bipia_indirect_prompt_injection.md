## Paper Information

**Title:** Benchmarking and Defending Against Indirect Prompt Injection Attacks on Large Language Models  
**Authors:** Jingwei Yi, Yueqi Xie, Bin Zhu, Emre Kiciman, Guangzhong Sun, Xing Xie, Fangzhao Wu  
**Year:** 2025  
**Venue:** KDD 2025  
**DOI / Link:** https://doi.org/10.1145/3690624.3709179  

## Core Idea

BIPIA studies prompt injection that arrives through external content rather than direct user input. It provides a benchmark and defense framing for indirect prompt injection in integrated applications.

## Main Contribution

- Introduces the BIPIA benchmark for indirect prompt injection.
- Identifies key causes of vulnerability in external-content handling.
- Proposes black-box and white-box defense methods.

## Method

- Evaluates LLMs on malicious external-content scenarios.
- Studies boundary-awareness and reminder-based defenses.
- Compares output quality and attack resistance.

## Experimental Evidence

**Datasets:** BIPIA benchmark tasks.  
**Models:** Existing LLMs; exact list is not fully visible in the accessible abstract.  
**Hardware:** Not specified.  
**Metrics:** Vulnerability under indirect prompt injection and defense effectiveness while preserving output quality.  
**Results:** The abstract reports universal vulnerability across evaluated LLMs and near-zero attack success in the white-box defense setting.  

## Limitations

- The accessible source does not include the full model table.
- The benchmark focuses on indirect prompt injection, not broader memory poisoning.
- Direct deployment costs are not discussed.

## Engineering Takeaways

- External content needs its own security benchmark.
- Boundary-awareness should be explicit in prompt construction and evaluation.
- A Phi-4-mini agent should be tested on indirect injection cases before any retrieval feature is enabled.

## Relevance

**Edge AI:** 4/5  
**Continual Learning:** 1/5  
**Memory Management:** 1/5  
**Context Poisoning / Security:** 5/5  
**Production Readiness:** 5/5  

This is one of the strongest papers for context-poisoning evaluation. It is directly useful as a regression benchmark for retrieval and tool integrations.
