# Comparison Matrix

| Paper | Topic | Main Idea | Best Engineering Takeaway | Edge Relevance | Use in Our System? |
|---|---|---|---|---:|---|
| Online Continual Learning for Embedded Devices | Continual learning for edge SLMs | Bring OCL onto embedded hardware with bounded resources. | Design CL loops around fixed memory/compute budgets first. | 5/5 | Yes, for on-device adaptation constraints. |
| Efficient Memory Management for Large Language Model Serving with PagedAttention | Memory management | Virtual-memory-style KV paging reduces waste in LLM serving. | Treat KV cache as a managed memory system, not a flat tensor. | 4/5 | Yes, for inference runtime design. |
| InfiniGen | Memory management | Batch scheduling plus memory-aware inference improves throughput under memory pressure. | Co-design scheduler and memory allocator together. | 4/5 | Yes, for multi-request edge serving. |
| vAttention | Memory management | Dynamic memory management without PagedAttention-style kernel changes. | Favor simpler memory abstractions when portability matters. | 4/5 | Yes, for lower-integration-cost serving. |
| On the Exploitability of Instruction Tuning | Context poisoning / security | Instruction tuning can make aligned models exploitable by prompt-level adversaries. | Security review must include post-tuning behavioral regressions. | 3/5 | Yes, for model update review gates. |
| InjecAgent | Prompt injection / tool agents | Benchmarks indirect prompt injection against tool-using agents. | Evaluate tool use under hostile retrieved content, not only benign tasks. | 4/5 | Yes, for agent red-team testing. |
| StruQ | Prompt injection defense | Structured query separation helps isolate instructions from untrusted data. | Separate trusted control tokens from retrieved content at the interface boundary. | 4/5 | Yes, as an application-layer defense. |
| Machine Against the RAG | Retrieval poisoning | Blocker documents can jam or distort RAG retrieval. | Retrieval pipelines need poisoning-aware ranking and ingestion checks. | 4/5 | Yes, for knowledge-base hygiene. |
| Let's Verify Step by Step | Verifiable learning | Process supervision improves correctness by verifying intermediate reasoning steps. | Add verifier signals earlier than final-output scoring. | 3/5 | Maybe, for verifier-guided adaptation loops. |
| A Survey on Large Language Model based Autonomous Agents | Agent memory / continual improvement | Surveys agent memory, planning, and feedback loops relevant to continual improvement. | Agent memory design should be explicit about store, retrieval, and update policy. | 3/5 | Maybe, as architecture framing. |
