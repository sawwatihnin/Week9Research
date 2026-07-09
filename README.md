# Week 9 Research Deliverable

## What This Folder Contains

- `Skill.md`: the exact markdown extraction format used for each paper.
- `papers/`: numbered PDFs downloaded from legal public sources.
- `summaries/`: concise engineering summaries aligned to the same extraction template.
- `comparison_matrix.md`: one-page comparison table for fast manager review.

## Why These Papers Were Selected

These papers were selected from Google Scholar-style topic searches and then verified against primary sources such as arXiv, conference proceedings, or publisher pages. The final set focuses on the three priorities in the current request:

- continual learning for edge SLMs
- memory management for edge SLM agents
- context poisoning, prompt injection, and retrieval poisoning

I prioritized peer-reviewed papers from 2022 onward with legal public PDFs. Where the requested SharePoint context-poisoning brief was not accessible from this environment, I used peer-reviewed public papers that cover the same threat surface.

## How Skill.md Was Applied

Every summary follows the same structure:

- paper information
- core idea
- main contribution
- method
- experimental evidence
- limitations
- engineering takeaways
- relevance scoring

Facts are separated from interpretation. If a dataset, hardware detail, or result was not visible in the accessible source, it is written as `Not specified`.

## Top 5 Findings

1. On-device continual learning is feasible only when update memory, latency, and replay budgets are explicit.
2. PEFT-style updates are more realistic than full retraining for Phi-4-mini on Jetson-class hardware.
3. KV-cache management is the central runtime bottleneck once an edge agent keeps longer sessions or serves multiple tasks.
4. Prompt injection is primarily an interface-boundary problem between trusted instructions and untrusted content.
5. Retrieval systems can be poisoned or jammed before generation begins, so ingestion and ranking need their own defenses.

## Recommended Architecture Direction for Phi-4-mini on Jetson Orin Nano

Recommended direction:

- Use Phi-4-mini with retrieval-first grounding and a small explicit memory manager instead of increasing context size indefinitely.
- Split memory into working memory, episodic memory, and curated semantic memory with different write and eviction rules.
- Prefer PEFT updates such as DoRA-style adapters for approved refreshes instead of unrestricted online fine-tuning.
- Add a replay and evaluation loop around the agent so failures can be re-scored before any update is promoted.
- Enforce prompt/data separation and run prompt-injection plus retrieval-poisoning regression tests before deployment.

## Notes

- The SharePoint file `Context Poisoning.docx` could not be accessed from this environment, so the context-poisoning section is grounded in peer-reviewed public papers instead.
- This version contains 10 peer-reviewed papers.
- All files in `papers/` are from legal public sources.
