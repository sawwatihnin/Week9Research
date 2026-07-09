## Paper Information

**Title:** StruQ: Defending Against Prompt Injection with Structured Queries  
**Authors:** Sizhe Chen, Julien Piet, Chawin Sitawarin, David Wagner  
**Year:** 2025  
**Venue:** USENIX Security Symposium 2025  
**DOI / Link:** https://arxiv.org/abs/2402.06363  

## Core Idea

StruQ separates trusted instructions from untrusted data and trains the model to follow only the trusted channel. It is a structural defense rather than a purely prompt-wording defense.

## Main Contribution

- Proposes structured queries with separate prompt and data channels.
- Introduces structured instruction tuning for injection resistance.
- Demonstrates stronger robustness with limited utility loss.

## Method

- Encodes prompts and data with a dedicated separator and frontend filter.
- Fine-tunes a model to follow instructions only from the prompt portion.
- Evaluates manual and optimization-based prompt injection attacks.

## Experimental Evidence

**Datasets:** Prompt-injection evaluation tasks; exact dataset names are not fully specified in the accessible excerpt.  
**Models:** Llama and Mistral family models.  
**Hardware:** Not specified.  
**Metrics:** Attack success rate and utility.  
**Results:** The accessible source reports manual attack success reduced to under 2%, TAP reduced from 97% to 9%, and GCG reduced from 97% to 58% on Llama.  

## Limitations

- It requires application and model-side changes.
- Optimization-based attacks still retain nontrivial success.
- The full utility table is not visible in the accessible excerpt.

## Engineering Takeaways

- Prompt/data separation should be encoded structurally, not just described in text.
- Frontend filtering matters because formatting attacks can break the boundary.
- This is one of the clearest design patterns for hardening a Jetson-hosted agent app.

## Relevance

**Edge AI:** 4/5  
**Continual Learning:** 1/5  
**Memory Management:** 1/5  
**Context Poisoning / Security:** 5/5  
**Production Readiness:** 5/5  

This paper is very actionable for system design. It gives both an interface rule and a model-hardening strategy.
