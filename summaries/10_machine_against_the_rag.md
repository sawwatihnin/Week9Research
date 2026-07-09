## Paper Information

**Title:** Machine Against the RAG: Jamming Retrieval-Augmented Generation with Blocker Documents  
**Authors:** Avital Shafran, Roei Schuster, Vitaly Shmatikov  
**Year:** 2025  
**Venue:** USENIX Security Symposium 2025  
**DOI / Link:** https://arxiv.org/abs/2406.05870  

## Core Idea

The paper shows that RAG systems over untrusted corpora can be jammed by blocker documents that interfere with retrieval and prevent useful answering. It moves the security focus earlier in the pipeline, from generation to retrieval.

## Main Contribution

- Introduces blocker-document jamming attacks for RAG.
- Demonstrates attacks that do not rely on instruction injection.
- Discusses defenses at the retrieval and ingestion layers.

## Method

- Inserts adversarial blocker documents into the retrievable corpus.
- Evaluates attack efficacy across multiple embeddings and LLMs.
- Uses black-box optimization to generate effective blockers.

## Experimental Evidence

**Datasets:** RAG corpora; exact datasets are not fully listed in the accessible abstract.  
**Models:** Several embeddings and LLMs.  
**Hardware:** Not specified.  
**Metrics:** Jamming effectiveness and downstream answer degradation.  
**Results:** The paper reports that a single blocker document can suppress correct answers for targeted queries and that existing safety metrics fail to capture this vulnerability.  

## Limitations

- The accessible abstract does not list the full benchmark table.
- The attack targets RAG pipelines, not all memory systems.
- Defenses are discussed but not fully resolved.

## Engineering Takeaways

- Retrieval can fail securely or insecurely before generation begins.
- Corpus ingestion needs provenance and poisoning checks.
- A local Phi-4-mini knowledge assistant should test ranking robustness, not only answer quality.

## Relevance

**Edge AI:** 4/5  
**Continual Learning:** 1/5  
**Memory Management:** 2/5  
**Context Poisoning / Security:** 5/5  
**Production Readiness:** 5/5  

This paper is directly relevant if you are considering RAG for Jetson. It argues for treating retrieval as part of the security boundary.
