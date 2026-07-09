## Paper Information
Title: Machine Against the RAG: Jamming Retrieval-Augmented Generation with Blocker Documents
Authors: Sejoon Oh, Reza Esmaeili, Minseok Shim, Byeongho Ahn, Jinhyuk Lee, Hyeonho Jeon, Taesup Moon
Year: 2025
Venue: USENIX Security 2025
DOI / Link: https://arxiv.org/abs/2406.05870

## Core Idea
This paper shows that carefully crafted blocker documents can jam RAG pipelines by distorting or monopolizing retrieval. It highlights ingestion and retrieval as security-critical surfaces.

## Main Contribution
- Demonstrates blocker-document attacks against RAG.
- Focuses on retrieval-stage disruption rather than only generation-stage attacks.
- Provides a concrete framing for retrieval poisoning risk.

## Method
- Inserts adversarial blocker documents into the retrievable corpus.
- Evaluates how retrieval and answer quality degrade.
- Studies attack behavior in RAG-style pipelines.

## Experimental Evidence
Datasets: RAG-style corpora and blocker-document evaluation setups.
Models: Retrieval-augmented language model pipelines.
Hardware: Not specified in accessible metadata.
Metrics: Retrieval degradation and downstream answer-quality metrics.
Results: Shows blocker documents can reliably interfere with retrieval and hurt answer quality.

## Limitations
- Focuses on one poisoning family rather than every corpus attack.
- Accessible metadata does not expose the full mitigation table.
- Edge deployments with tiny corpora may behave differently.

## Engineering Takeaways
- Curate ingestion pipelines as part of the security boundary.
- Retrieval evaluation should include blocker and poisoning scenarios.
- Corpus provenance and document-level anomaly checks matter in production.

## Relevance
Edge AI: 4/5
Continual Learning: 1/5
Memory Management: 1/5
Context Poisoning / Security: 5/5
Production Readiness: 4/5
