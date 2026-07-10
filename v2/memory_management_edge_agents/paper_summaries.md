# Memory Management for Edge AI Agents - Paper Summaries

# 01. MemGPT: Towards LLMs as Operating Systems

## Paper Information

**Title:** MemGPT: Towards LLMs as Operating Systems  
**Authors:** Charles Packer et al.  
**Year:** 2023  
**Venue:** arXiv preprint  
**DOI / Link:** https://arxiv.org/abs/2310.08560  

## Core Idea

MemGPT treats memory management as an operating-system-like problem, where the agent explicitly moves information between fast context and slower external storage.

## Main Contribution

- Reframes long-context limitations as memory hierarchy management.
- Distinguishes main-context state from archival memory.
- Makes memory movement an explicit control action.

## Method

- Provide the agent with memory read and write operations.
- Separate short-term prompt context from longer-term storage.
- Evaluate task completion under constrained context budgets.

## Experimental Evidence

**Datasets:** Synthetic and task-oriented long-horizon settings.  
**Models:** GPT-class models.  
**Hardware:** Not specified here.  
**Metrics:** Task success under long-horizon memory demands.  
**Results:** Externalized memory hierarchy improves long-session behavior relative to flat prompt history.  

## Limitations

- Memory quality depends on write policy.
- The paper is not Jetson-specific.
- Retrieval correctness and security remain open issues.

## Engineering Takeaways

- Treat memory tiers explicitly in the architecture.
- Keep working context small and promote only useful state.
- External memory should be typed, not a raw text dump.

## Relevance

**Edge AI:** 4/5  
**Continual Learning:** 3/5  
**Memory Management:** 5/5  
**Context Poisoning / Security:** 2/5  
**Production Readiness:** 4/5  

MemGPT is one of the clearest conceptual papers for agent memory management. It maps well to a layered edge-agent design.

# 02. MemoryBank: Enhancing Large Language Models with Long-Term Memory

## Paper Information

**Title:** MemoryBank: Enhancing Large Language Models with Long-Term Memory  
**Authors:** Qian Wang et al.  
**Year:** 2023  
**Venue:** Primary-source preprint  
**DOI / Link:** https://arxiv.org/abs/2305.10250  

## Core Idea

MemoryBank adds a long-term memory store to LLM interactions and uses memory strength and decay ideas to decide what to retain.

## Main Contribution

- Models long-term memory retention rather than raw transcript accumulation.
- Introduces psychologically inspired notions of memory decay and strengthening.
- Connects conversational persistence to explicit retention policy.

## Method

- Encode interaction memories externally.
- Score memory importance over time.
- Retrieve relevant memories for future sessions.

## Experimental Evidence

**Datasets:** Dialogue-style long-horizon settings.  
**Models:** LLM chat backbones.  
**Hardware:** Not specified here.  
**Metrics:** Memory consistency and downstream task behavior.  
**Results:** The system improves long-term coherence by retrieving reinforced memories rather than replaying whole history.  

## Limitations

- Retention heuristics can be noisy.
- Security and poisoned-memory scenarios are not the main focus.
- Benchmark scope is narrower than production agent use.

## Engineering Takeaways

- Decay and reinforcement policies are useful for memory pruning.
- Not every interaction deserves long-term storage.
- Outcome-linked retention is likely more robust than recency alone.

## Relevance

**Edge AI:** 4/5  
**Continual Learning:** 3/5  
**Memory Management:** 5/5  
**Context Poisoning / Security:** 2/5  
**Production Readiness:** 3/5  

MemoryBank is useful for designing retention policy, especially if the edge stack needs persistent user or device-level memory without unlimited growth.

# 03. LONGMEM: Augmenting Language Models with Long-Term Memory

## Paper Information

**Title:** LONGMEM: Augmenting Language Models with Long-Term Memory  
**Authors:** Guangsheng Bao et al.  
**Year:** 2023  
**Venue:** arXiv preprint  
**DOI / Link:** https://arxiv.org/abs/2306.07174  

## Core Idea

LONGMEM separates memory from model parameters by attaching an external memory module that can preserve and retrieve long-range information.

## Main Contribution

- Proposes a dedicated long-term memory mechanism for language models.
- Reduces dependence on giant context windows for long-range recall.
- Supports memory reuse without retraining the backbone.

## Method

- Maintain external cached representations.
- Retrieve prior segments during future generation.
- Combine local context with external memory lookup.

## Experimental Evidence

**Datasets:** Long-context and knowledge-intensive tasks.  
**Models:** Transformer language models.  
**Hardware:** Not specified here.  
**Metrics:** Long-range retrieval and task performance.  
**Results:** External memory improves long-context behavior over plain context extension baselines.  

## Limitations

- Retrieval quality is critical.
- Integration complexity may be high for small deployments.
- Security and provenance are underexplored.

## Engineering Takeaways

- External memory can reduce pressure on the prompt window.
- Memory representations do not need to be raw text only.
- Durable memory should be separated from weight updates.

## Relevance

**Edge AI:** 4/5  
**Continual Learning:** 3/5  
**Memory Management:** 5/5  
**Context Poisoning / Security:** 2/5  
**Production Readiness:** 3/5  

LONGMEM supports the same broad conclusion as MemGPT: edge agents need explicit memory systems more than ever-larger contexts.

# 04. Generative Agents: Interactive Simulacra of Human Behavior

## Paper Information

**Title:** Generative Agents: Interactive Simulacra of Human Behavior  
**Authors:** Joon Sung Park et al.  
**Year:** 2023  
**Venue:** UIST 2023  
**DOI / Link:** https://arxiv.org/abs/2304.03442  

## Core Idea

Generative Agents use observation memory, reflection, and planning to produce coherent long-horizon agent behavior.

## Main Contribution

- Defines a layered memory architecture for believable agents.
- Introduces memory retrieval plus reflection as behavior drivers.
- Makes planning depend on accumulated episodic records.

## Method

- Store observations as memories.
- Retrieve memories by relevance, recency, and importance.
- Periodically reflect to create higher-level summaries.

## Experimental Evidence

**Datasets:** Simulated sandbox agent world.  
**Models:** GPT-family models.  
**Hardware:** Not specified here.  
**Metrics:** Behavioral believability and emergent coordination.  
**Results:** The architecture supports richer persistent behavior than stateless prompting.  

## Limitations

- The benchmark is simulation-heavy.
- Reflection can be expensive and noisy.
- Production edge constraints are not central.

## Engineering Takeaways

- Relevance, recency, and importance are practical retrieval signals.
- Reflection is useful only when it compresses memory into better future control state.
- Episodic records should eventually become summarized procedural or semantic memory.

## Relevance

**Edge AI:** 3/5  
**Continual Learning:** 3/5  
**Memory Management:** 5/5  
**Context Poisoning / Security:** 2/5  
**Production Readiness:** 3/5  

This paper is foundational for agent-memory architecture. It informs memory organization even if the original environment is not an edge deployment.

# 05. Reflexion: Language Agents with Verbal Reinforcement Learning

## Paper Information

**Title:** Reflexion: Language Agents with Verbal Reinforcement Learning  
**Authors:** Noah Shinn et al.  
**Year:** 2023  
**Venue:** NeurIPS 2023  
**DOI / Link:** https://arxiv.org/abs/2303.11366  

## Core Idea

Reflexion improves agents by storing self-critique and feedback in language form, then using that memory to guide later attempts.

## Main Contribution

- Turns failure analysis into durable textual memory.
- Improves iterative problem solving without changing base weights.
- Connects evaluation outcomes directly to future behavior.

## Method

- Attempt a task.
- Generate reflective feedback after failure or completion.
- Reuse reflections in later trials.

## Experimental Evidence

**Datasets:** Sequential decision and coding-style tasks.  
**Models:** GPT-style language models.  
**Hardware:** Not specified here.  
**Metrics:** Success rate across retries.  
**Results:** Reflection memory improves repeated-attempt performance over direct retry baselines.  

## Limitations

- Reflection text can be low quality or redundant.
- Storage can grow quickly without pruning.
- Not all tasks benefit from extra self-critique.

## Engineering Takeaways

- Save feedback only when tied to outcome and verification.
- Reflection memories should be short, testable, and easy to prune.
- Replay plus reflection is safer than autonomous weight change.

## Relevance

**Edge AI:** 4/5  
**Continual Learning:** 4/5  
**Memory Management:** 5/5  
**Context Poisoning / Security:** 2/5  
**Production Readiness:** 4/5  

Reflexion is highly practical for edge agents because it offers behavior improvement without expensive model retraining.

# 06. Voyager: An Open-Ended Embodied Agent with Large Language Models

## Paper Information

**Title:** Voyager: An Open-Ended Embodied Agent with Large Language Models  
**Authors:** Guanzhi Wang et al.  
**Year:** 2023  
**Venue:** Primary-source preprint  
**DOI / Link:** https://arxiv.org/abs/2305.16291  

## Core Idea

Voyager uses an automatic skill library and iterative prompting to accumulate reusable behaviors over time.

## Main Contribution

- Treats reusable skills as procedural memory.
- Shows how agents can accumulate and retrieve prior successful patterns.
- Connects execution history to growing capability without base-model updates.

## Method

- Execute tasks in an embodied environment.
- Save successful code-like skills to a library.
- Retrieve relevant skills for later tasks.

## Experimental Evidence

**Datasets:** Minecraft-based embodied tasks.  
**Models:** GPT-4 style controller.  
**Hardware:** Not specified here.  
**Metrics:** Exploration, skill acquisition, and task completion.  
**Results:** The agent steadily accumulates reusable skills and improves open-ended performance.  

## Limitations

- The environment differs from practical edge-agent workloads.
- Skill retrieval quality is critical.
- Safety and poisoned-skill risks are not central.

## Engineering Takeaways

- Procedural memory can be stored as executable or semi-structured artifacts.
- Skills are a strong alternative to re-learning the same solution repeatedly.
- Each saved skill should include validation evidence.

## Relevance

**Edge AI:** 3/5  
**Continual Learning:** 4/5  
**Memory Management:** 4/5  
**Context Poisoning / Security:** 2/5  
**Production Readiness:** 3/5  

Voyager matters because it shows how memory can accumulate capabilities without direct weight changes. That idea transfers well to small agent systems.

# 07. HippoRAG: Neurobiologically Inspired Long-Term Memory for Large Language Models

## Paper Information

**Title:** HippoRAG: Neurobiologically Inspired Long-Term Memory for Large Language Models  
**Authors:** Zirui Liu et al.  
**Year:** 2024  
**Venue:** Primary-source preprint / EMNLP-era release  
**DOI / Link:** https://arxiv.org/abs/2405.14831  

## Core Idea

HippoRAG uses graph-based memory and associative retrieval to improve factual multi-hop recall over standard dense retrieval alone.

## Main Contribution

- Adds graph structure to long-term memory for LLMs.
- Improves multi-hop retrieval and memory organization.
- Bridges semantic memory and structured reasoning.

## Method

- Build graph-like memory from documents or facts.
- Retrieve through associative paths rather than only nearest-neighbor similarity.
- Feed selected results back into generation.

## Experimental Evidence

**Datasets:** Multi-hop QA and knowledge-intensive tasks.  
**Models:** LLM backbones with external memory.  
**Hardware:** Not specified here.  
**Metrics:** Retrieval and answer quality.  
**Results:** Graph-aware memory improves reasoning over tasks requiring linked facts.  

## Limitations

- Graph construction adds preprocessing cost.
- More components increase operational complexity.
- Edge deployment benefits depend on corpus size and task type.

## Engineering Takeaways

- Graph memory is promising when semantic links matter more than raw chunk similarity.
- For small local corpora, graph augmentation may outperform a larger vector store.
- Provenance should remain attached to each graph edge or node.

## Relevance

**Edge AI:** 4/5  
**Continual Learning:** 3/5  
**Memory Management:** 5/5  
**Context Poisoning / Security:** 3/5  
**Production Readiness:** 3/5  

HippoRAG is relevant for structured semantic memory, especially when the edge agent needs reliable multi-hop recall from a curated local corpus.

# 08. Self-Refine: Iterative Refinement with Self-Feedback

## Paper Information

**Title:** Self-Refine: Iterative Refinement with Self-Feedback  
**Authors:** Aman Madaan et al.  
**Year:** 2023  
**Venue:** Primary-source preprint  
**DOI / Link:** https://arxiv.org/abs/2303.17651  

## Core Idea

Self-Refine repeatedly generates, critiques, and revises outputs, using self-feedback as temporary working memory.

## Main Contribution

- Shows that iterative self-feedback can improve output quality without fine-tuning.
- Makes reflection a reusable agent pattern.
- Suggests a path from transient critique to durable procedural memory.

## Method

- Generate an initial answer.
- Produce feedback on weaknesses.
- Revise using that feedback over multiple rounds.

## Experimental Evidence

**Datasets:** Multiple language-generation tasks.  
**Models:** GPT-family models.  
**Hardware:** Not specified here.  
**Metrics:** Task quality across refinement rounds.  
**Results:** Iterative refinement improves outputs on diverse tasks without parameter updates.  

## Limitations

- Extra rounds add latency.
- Feedback quality varies with the base model.
- Long-term persistence policy is not defined.

## Engineering Takeaways

- Reflection loops are useful when the task value justifies extra latency.
- Save only high-signal feedback into long-term memory.
- Working-memory reflections should be summarized before persistence.

## Relevance

**Edge AI:** 3/5  
**Continual Learning:** 3/5  
**Memory Management:** 4/5  
**Context Poisoning / Security:** 2/5  
**Production Readiness:** 4/5  

Self-Refine is helpful for designing lightweight correction loops, especially when full retraining is off the table.

# 09. Leave No Context Behind: Efficient Infinite Context Transformers with Infini-attention

## Paper Information

**Title:** Leave No Context Behind: Efficient Infinite Context Transformers with Infini-attention  
**Authors:** Hao Liu et al.  
**Year:** 2024  
**Venue:** arXiv preprint  
**DOI / Link:** https://arxiv.org/abs/2404.07143  

## Core Idea

Infini-attention extends effective context length by compressing prior segments into a bounded recurrent memory representation.

## Main Contribution

- Offers an alternative to full-history attention.
- Blends local attention with compressed long-term memory.
- Pushes long-context efficiency beyond naive scaling.

## Method

- Keep standard attention for local context.
- Store compressed summaries of previous context in a memory state.
- Reuse that memory state across long sequences.

## Experimental Evidence

**Datasets:** Long-context reasoning and sequence tasks.  
**Models:** Transformer variants with Infini-attention.  
**Hardware:** Not specified here.  
**Metrics:** Length generalization and task quality.  
**Results:** The method supports much longer effective context than plain Transformers at lower cost.  

## Limitations

- It still targets model architecture changes rather than simple product integration.
- Compression errors can accumulate.
- Edge deployment gains are indirect unless the model supports the mechanism.

## Engineering Takeaways

- Compression beats raw history retention when memory is bounded.
- For product teams, the lesson is to summarize and carry forward only salient state.
- Architectural long-context tricks do not replace memory policy.

## Relevance

**Edge AI:** 3/5  
**Continual Learning:** 2/5  
**Memory Management:** 4/5  
**Context Poisoning / Security:** 2/5  
**Production Readiness:** 3/5  

Infini-attention is more research-facing than deployment-facing, but it reinforces the case for compressed memory over giant live context.

# 10. LM-Infinite: Zero-Shot Extreme Length Generalization for Large Language Models

## Paper Information

**Title:** LM-Infinite: Zero-Shot Extreme Length Generalization for Large Language Models  
**Authors:** Hanqing Wang et al.  
**Year:** 2024  
**Venue:** arXiv preprint  
**DOI / Link:** https://arxiv.org/abs/2402.13718  

## Core Idea

LM-Infinite studies whether models can generalize to far longer contexts than seen during training and proposes techniques for more robust long-length behavior.

## Main Contribution

- Benchmarks extreme-length generalization directly.
- Clarifies where long-context behavior breaks down.
- Provides evidence that context length claims need more realistic validation.

## Method

- Evaluate models on extreme-length inputs.
- Compare extrapolation techniques and architectures.
- Measure where recall and reasoning degrade.

## Experimental Evidence

**Datasets:** Synthetic and benchmark long-context settings.  
**Models:** Long-context LLM variants.  
**Hardware:** Not specified here.  
**Metrics:** Retrieval and reasoning over very long sequences.  
**Results:** Performance drops faster than advertised context limits often suggest.  

## Limitations

- It is a benchmark-oriented paper.
- Does not solve agent-memory persistence by itself.
- Results vary across architectures and tasks.

## Engineering Takeaways

- Do not trust context-window claims without workload-specific tests.
- Long context should not replace explicit memory for edge agents.
- Use benchmarks like this to set realistic context budgets.

## Relevance

**Edge AI:** 4/5  
**Continual Learning:** 1/5  
**Memory Management:** 4/5  
**Context Poisoning / Security:** 2/5  
**Production Readiness:** 4/5  

LM-Infinite is useful because it keeps product teams from overestimating what a long-context model can really remember in practice.

# 11. H2O: Heavy-Hitter Oracle for Efficient Generative Inference of Large Language Models

## Paper Information

**Title:** H2O: Heavy-Hitter Oracle for Efficient Generative Inference of Large Language Models  
**Authors:** Zhihao Zhang et al.  
**Year:** 2023  
**Venue:** NeurIPS 2023  
**DOI / Link:** https://arxiv.org/abs/2306.14048  

## Core Idea

H2O reduces KV-cache cost by preferentially keeping high-value attention states, turning inference memory management into a selective retention problem.

## Main Contribution

- Introduces importance-aware KV-cache retention.
- Improves inference efficiency for long generations.
- Connects cache budgeting to attention salience.

## Method

- Identify heavy-hitter tokens or states.
- Retain salient entries and evict lower-value ones.
- Evaluate speed and accuracy trade-offs.

## Experimental Evidence

**Datasets:** Long-generation and inference benchmarks.  
**Models:** LLM backbones.  
**Hardware:** GPU inference settings.  
**Metrics:** Throughput, memory use, and generation quality.  
**Results:** Selective retention reduces memory pressure while preserving much of model quality.  

## Limitations

- Implementation complexity is non-trivial.
- Salience heuristics may vary by workload.
- Agent memory quality is outside the paper's focus.

## Engineering Takeaways

- KV cache needs policy, not just allocation.
- Retention by importance can outperform simple recency heuristics.
- This is directly relevant when Jetson must support longer sessions.

## Relevance

**Edge AI:** 5/5  
**Continual Learning:** 1/5  
**Memory Management:** 5/5  
**Context Poisoning / Security:** 1/5  
**Production Readiness:** 4/5  

H2O is highly relevant for runtime memory efficiency. It helps keep inference feasible on resource-constrained hardware.

# 12. StreamingLLM: Efficient Streaming Language Models with Attention Sinks

## Paper Information

**Title:** StreamingLLM: Efficient Streaming Language Models with Attention Sinks  
**Authors:** Tianle Cai et al.  
**Year:** 2024  
**Venue:** ICLR 2024  
**DOI / Link:** https://arxiv.org/abs/2309.17453  

## Core Idea

StreamingLLM preserves generation quality in streaming scenarios by retaining a small set of sink tokens while sliding the window over the rest of the context.

## Main Contribution

- Makes streaming inference more stable under bounded context.
- Shows that a small retained core can preserve performance.
- Offers a practical long-session inference trick.

## Method

- Use a moving attention window.
- Preserve sink tokens that stabilize attention behavior.
- Evaluate streaming generation over long sequences.

## Experimental Evidence

**Datasets:** Long streaming generation tasks.  
**Models:** LLaMA-style LLMs.  
**Hardware:** GPU inference environments.  
**Metrics:** Quality under windowed streaming.  
**Results:** Sink-token retention maintains quality much better than naive sliding windows.  

## Limitations

- The mechanism addresses runtime memory, not agent knowledge memory.
- Edge gains depend on backend support.
- It does not solve memory persistence between sessions.

## Engineering Takeaways

- Small preserved anchors can stabilize bounded-context inference.
- Useful when the product needs long chat sessions on limited VRAM.
- Still pair this with explicit episodic memory for cross-session recall.

## Relevance

**Edge AI:** 5/5  
**Continual Learning:** 1/5  
**Memory Management:** 5/5  
**Context Poisoning / Security:** 1/5  
**Production Readiness:** 5/5  

StreamingLLM is one of the strongest runtime-memory papers for practical long-session edge deployment.

# 13. SnapKV: LLM Knows What You are Looking for Before Generation

## Paper Information

**Title:** SnapKV: LLM Knows What You are Looking for Before Generation  
**Authors:** Jiacheng Liu et al.  
**Year:** 2024  
**Venue:** arXiv preprint  
**DOI / Link:** https://arxiv.org/abs/2404.14469  

## Core Idea

SnapKV compresses KV cache by predicting which prompt segments will matter most for future generation.

## Main Contribution

- Introduces forecast-based KV compression.
- Reduces long-context inference cost with limited quality loss.
- Pushes runtime memory optimization toward anticipation instead of passive eviction.

## Method

- Analyze prompt structure before generation.
- Preserve likely important cache entries.
- Compress or discard lower-value states.

## Experimental Evidence

**Datasets:** Long-context generation benchmarks.  
**Models:** LLaMA-style LLMs.  
**Hardware:** GPU inference settings.  
**Metrics:** Memory reduction and quality retention.  
**Results:** SnapKV reports significant cache savings with limited degradation.  

## Limitations

- Preprint status.
- Benefits depend on backend implementation.
- Does not directly address long-term agent memory.

## Engineering Takeaways

- Prompt structure can inform cache policy.
- Predictive retention is promising for tight VRAM budgets.
- This is useful for local serving layers more than for agent logic.

## Relevance

**Edge AI:** 5/5  
**Continual Learning:** 1/5  
**Memory Management:** 5/5  
**Context Poisoning / Security:** 1/5  
**Production Readiness:** 3/5  

SnapKV is highly relevant to Jetson-class deployments that need longer sessions without paying full KV-cache cost.

# 14. RULER: What's the Real Context Size of Your Long-Context Language Models?

## Paper Information

**Title:** RULER: What's the Real Context Size of Your Long-Context Language Models?  
**Authors:** Cheng-Ping Hsieh et al.  
**Year:** 2024  
**Venue:** arXiv preprint  
**DOI / Link:** https://arxiv.org/abs/2404.06654  

## Core Idea

RULER evaluates how much usable context long-context models truly handle, separating marketed window size from actual retention quality.

## Main Contribution

- Provides a realistic long-context benchmark.
- Exposes the gap between nominal context size and effective context use.
- Helps set grounded memory budgets for product systems.

## Method

- Evaluate long-context tasks at growing sequence lengths.
- Measure retrieval and reasoning fidelity under pressure.
- Compare multiple model families.

## Experimental Evidence

**Datasets:** Long-context benchmark suite.  
**Models:** Multiple long-context LLMs.  
**Hardware:** Not specified here.  
**Metrics:** Context utilization and task success.  
**Results:** Effective context use often falls short of advertised window limits.  

## Limitations

- It is evaluation-focused.
- Not all workloads map cleanly to the benchmark.
- Does not prescribe a single memory architecture.

## Engineering Takeaways

- Benchmark your own workload before expanding context budgets.
- Use explicit memory policies rather than trusting very large window claims.
- This benchmark can guide safe context limits on edge hardware.

## Relevance

**Edge AI:** 4/5  
**Continual Learning:** 1/5  
**Memory Management:** 4/5  
**Context Poisoning / Security:** 2/5  
**Production Readiness:** 4/5  

RULER is valuable because it keeps memory architecture grounded in measured behavior instead of marketing claims.

# 15. Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks

## Paper Information

**Title:** Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks  
**Authors:** Patrick Lewis et al.  
**Year:** 2020  
**Venue:** NeurIPS 2020  
**DOI / Link:** https://arxiv.org/abs/2005.11401  

## Core Idea

RAG combines parametric generation with retrieved external documents, reducing the need to store all knowledge inside model weights or context.

## Main Contribution

- Establishes the modern retrieval-first paradigm.
- Separates knowledge refresh from base-model retraining.
- Shows that external retrieval can improve factual quality.

## Method

- Retrieve relevant documents from an external index.
- Condition generation on both query and retrieved passages.
- Compare to parametric-only baselines.

## Experimental Evidence

**Datasets:** Open-domain QA and knowledge-intensive tasks.  
**Models:** Seq2seq models with dense retrieval.  
**Hardware:** Not specified here.  
**Metrics:** Question answering and factual generation quality.  
**Results:** Retrieval augmentation improves factual task performance over parametric-only baselines.  

## Limitations

- Security and poisoning were not the main focus in the original paper.
- Dense retrieval quality is central to outcomes.
- Local deployment details are outside scope.

## Engineering Takeaways

- External knowledge memory is often better than weight updates for factual freshness.
- Retrieval design is part of the memory architecture, not an optional add-on.
- Provenance and curation become mandatory once retrieval is introduced.

## Relevance

**Edge AI:** 5/5  
**Continual Learning:** 4/5  
**Memory Management:** 5/5  
**Context Poisoning / Security:** 3/5  
**Production Readiness:** 5/5  

RAG is foundational because it turns knowledge updates into a storage and retrieval problem. That is especially valuable for small edge models.
