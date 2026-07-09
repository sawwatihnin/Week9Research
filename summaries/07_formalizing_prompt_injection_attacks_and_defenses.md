## Paper Information

**Title:** Formalizing and Benchmarking Prompt Injection Attacks and Defenses  
**Authors:** Yupei Liu, Yuqi Jia, Runpeng Geng, Jinyuan Jia, Neil Zhenqiang Gong  
**Year:** 2024  
**Venue:** USENIX Security Symposium 2024  
**DOI / Link:** https://arxiv.org/abs/2310.12815  

## Core Idea

This paper formalizes prompt injection as a benchmarkable security problem rather than a collection of case studies. It compares multiple attacks and defenses under a shared evaluation framework.

## Main Contribution

- Proposes a general framework for prompt injection attacks.
- Builds a systematic benchmark across models, tasks, attacks, and defenses.
- Introduces a composite attack derived from the framework.

## Method

- Formalizes prompt injection attack structure.
- Evaluates 5 attack types and 10 defenses across multiple tasks and models.
- Publishes a platform for future comparative evaluation.

## Experimental Evidence

**Datasets:** Seven tasks; specific datasets are not listed in the accessible abstract.  
**Models:** Ten LLMs.  
**Hardware:** Not specified.  
**Metrics:** Comparative security performance across attacks and defenses.  
**Results:** The paper reports a systematic benchmark showing meaningful variation across defenses and exposing the limits of ad hoc mitigations.  

## Limitations

- The accessible abstract does not expose all task-level details.
- The work is evaluation-heavy rather than deployment-specific.
- It does not directly address long-term memory poisoning.

## Engineering Takeaways

- Treat prompt injection as a benchmarked regression class.
- A defense claim is weak unless it has been evaluated across multiple attack families.
- Security testing for edge agents should include both prompt and tool/retrieval pathways.

## Relevance

**Edge AI:** 3/5  
**Continual Learning:** 1/5  
**Memory Management:** 1/5  
**Context Poisoning / Security:** 5/5  
**Production Readiness:** 5/5  

This is one of the best evaluation references for hardening an agent stack. It is directly useful for building a repeatable security test harness.
