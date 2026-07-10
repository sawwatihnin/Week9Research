# Version 2 Comparison Matrix

| Topic | Strongest Pattern in New Literature | Most Practical Technique for Phi-4-mini | Biggest Jetson Risk | Recommended First Implementation Step |
|---|---|---|---|---|
| Continual Learning for Edge SLMs | Bounded PEFT beats unrestricted online weight updates | LoRA / QLoRA style offline adapter refresh with replay validation | Forgetting plus unstable local update cost | Build a curated replay set and gate adapter promotion behind evaluation |
| Memory Management for Edge AI Agents | Layered memory outperforms raw long-context growth | Small working memory plus episodic SQLite log and selective retrieval | KV-cache pressure and memory sprawl | Separate working, episodic, semantic, and procedural memory writes |
| Context Poisoning | Security failures cluster at trust boundaries, retrieval, and tool inputs | Structured prompt/data isolation plus retrieval hygiene | Poisoned corpora and indirect prompt injection | Add schema-validated tool boundaries and adversarial replay tests |
| Evaluation Systems | Production reliability comes from replay, traces, and deterministic scoring | Trace logging plus regression suites on real workflows | Non-deterministic evaluation noise and weak observability | Store every failure trace and replay it before promoting changes |

## Quick Ranking for the Current Edge Stack

| Candidate Direction | Value | Cost | Risk | Recommendation |
|---|---|---:|---:|---|
| Retrieval-first adaptation | High | Medium | Medium | Implement now |
| Offline PEFT refreshes | High | Medium | Medium | Implement after replay harness exists |
| On-device online fine-tuning | Medium | High | High | Prototype only |
| Layered memory manager | High | Medium | Medium | Implement now |
| Long raw context expansion | Medium | High | High | Avoid as the main strategy |
| Prompt/data compartmentalization | High | Low | Low | Implement now |
| Security replay harness | High | Medium | Low | Implement now |
| Tooling-backed observability | High | Medium | Low | Implement now |
