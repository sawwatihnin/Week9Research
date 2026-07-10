# Week 9 Research Version 2

This subtree expands the existing Week 9 repository without modifying Version 1 artifacts.

## What is new here

- Four topic-specific expansions under `v2/`.
- Approximately 15 additional papers or primary-source technical reports per topic.
- A new `advanced_research.md` for each topic focused on synthesis rather than per-paper recap.
- A new cross-topic comparison matrix and Version 2 synthesis report.

## Structure

- `continual_learning_edge_slms/`
- `memory_management_edge_agents/`
- `context_poisoning/`
- `evaluation_systems/`
- `comparison_matrix_v2.md`
- `research_synthesis_v2.md`

## Notes on source handling

Version 1 already contains a local `papers/` directory with downloaded PDFs. This Version 2 expansion keeps the repository additive and lightweight, so each new paper entry records a primary source link in the summary set and index instead of mirroring every PDF into the workspace.

## Selection policy

- Prefer 2022 onward where the literature is mature enough.
- Use older foundational papers only when they remain operationally important.
- Label foundational entries explicitly in the topic index.
- Keep summaries implementation-focused and aligned to `Week9Research/Skill.md`.

## Why this shape

The existing repository is already readable for manager review. This Version 2 layout preserves that readability while separating the new literature from the original ten-paper set.
