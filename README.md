# Week 9 Research Deliverable

## What This Folder Contains

- `Skill.md`: the exact extraction template used for each paper summary.
- `papers/`: downloaded PDFs when legally accessible, or placeholder markdown files when a PDF was not downloaded.
- `summaries/`: concise engineering-focused paper extractions.
- `comparison_matrix.md`: one-table comparison for rapid review.

## Why These Papers Were Selected

This set focuses on four engineering themes relevant to edge agents: continual learning under device constraints, memory management for efficient inference, prompt/context poisoning risks, and verifier-oriented learning patterns that are adjacent to RELAI.ai-style continual improvement. I prioritized papers from 2022 onward and preferred sources with accessible primary metadata. When a venue or result detail was not directly visible from the accessible source, I marked that gap explicitly rather than guessing.

## How `Skill.md` Was Applied

Each summary uses the same sections:

- paper metadata
- core idea
- main contribution
- method
- experimental evidence
- limitations
- engineering takeaways
- relevance scoring

The summaries are intentionally concise and written for engineering decision support rather than literature-review prose.

## Biggest Findings

- Edge continual learning remains dominated by systems constraints: memory budget, scheduling, and bounded adaptation matter as much as model quality.
- Runtime memory management is now a first-class design problem for agent systems because KV-cache behavior directly affects throughput and deployability.
- Prompt injection and retrieval poisoning are practical application-layer risks, especially for tool-using or RAG-based agents.
- Verifier-style supervision is promising for continual agent improvement, but directly peer-reviewed work that cleanly matches "verifiable continual learning for agents" is still sparse; proximate verification papers are more mature than end-to-end agent CL papers.

## Notes

- I used placeholders in `papers/` where a PDF was not downloaded during collection.
- Two papers are included for topic coverage with explicit source-verification caveats rather than inferred metadata.
