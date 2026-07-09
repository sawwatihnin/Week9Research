# Research Synthesis

This report synthesizes the current `Week9Research` corpus as a whole. It focuses on recurring patterns across the reviewed papers rather than re-summarizing them one by one.

## Section 1 — Overall Consensus

- Most papers agree that edge AI is primarily a systems problem, not just a modeling problem.
- Memory, latency, and update budget constraints appear repeatedly as the dominant design drivers for edge deployment.
- The corpus consistently favors structured, bounded adaptation over unrestricted online learning.
- PEFT-style updates are treated as more realistic than full fine-tuning for constrained devices.
- Retrieval and memory layers are repeatedly treated as separate engineering subsystems, not just extensions of the prompt.
- Security papers consistently argue that prompt injection and retrieval poisoning are application-boundary failures, not merely model-behavior failures.
- Best-practice patterns emerging across the corpus:
  - explicit memory budgeting
  - retrieval-first grounding
  - structured separation between trusted instructions and untrusted content
  - regression-style evaluation for agent behavior
  - replay or evaluator loops before promoting changes

## Section 2 — Continual Learning

### What the corpus recommends

The reviewed papers lean toward hybrid systems:

- use retrieval and memory for most adaptation
- use PEFT for approved model updates
- avoid unrestricted continual fine-tuning on-device

### Why

- Edge continual learning papers emphasize memory and compute ceilings.
- PEFT papers show that small, targeted updates are much more realistic than full retraining.
- Agent-loop papers suggest many failures can be corrected with replay, planning, and evaluation rather than immediate parameter updates.
- Security papers imply that unrestricted self-updating systems increase operational risk.

### Catastrophic forgetting

- Catastrophic forgetting remains a central concern whenever local model weights are updated repeatedly.
- The corpus does not present strong support for continuous always-on fine-tuning in production.
- The recurring mitigation pattern is to reduce how often weights change and to move most adaptation into retrieval, memory, and replay.

### LoRA / PEFT / QLoRA

- PEFT is clearly supported by the corpus through DoRA-style results.
- LoRA-class methods are treated as the practical baseline for constrained adaptation.
- QLoRA is part of the broader design space, but it is not directly represented in the reviewed paper set, so it should be treated as adjacent rather than directly supported here.
- The practical consensus is: if weights must change, prefer adapter-style updates over full fine-tuning.

### Replay

- Replay appears indirectly as one of the most production-sensible continual improvement mechanisms.
- The corpus repeatedly favors replay and evaluator loops over online self-modification.
- Replay helps both quality and safety because failures can be re-tested before deployment.

### EWC

- EWC is not a recurring recommendation in the reviewed set.
- Based on this corpus alone, it is not a primary engineering direction.

### Offline learning

- Offline or scheduled learning is better aligned with the papers than fully online continuous updates.
- The practical pattern is:
  - collect failures and useful examples
  - review them
  - run bounded offline adapter updates
  - replay and regress before promotion

### Human-approved learning

- Human approval does not appear as a dominant formal method in the corpus, but it is implied by the safer update patterns.
- For production, the reviewed papers support gating model changes behind review more than they support autonomous self-updating.

### What would I implement today?

- Retrieval-first adaptation for daily behavior changes.
- Episodic memory for recent interactions and failures.
- PEFT-based offline adapter updates on curated batches.
- Failure replay and regression checks before any new adapter is deployed.
- No autonomous online fine-tuning on-device.

## Section 3 — Memory Management

### Most common memory architecture

The most common architecture across the corpus is a layered memory system:

- small active working state
- persistent retrieved context
- structured stored experience
- explicit runtime memory management for KV cache and session state

### How memory is organized

#### Working memory

- short-lived task state
- active prompt context
- current tool outputs
- selected retrieval results

#### Episodic memory

- prior failures
- recent interaction traces
- execution descriptions
- outcome-linked examples for replay

#### Semantic memory

- stable domain knowledge
- curated documents
- retrieved structured facts
- long-lived reference material

#### Procedural memory

- plans
- tool-usage policies
- workflows
- evaluator and control rules

### Large context windows or retrieval-based memory?

The corpus strongly favors retrieval-based memory over simply increasing context size.

Why:

- larger context increases memory pressure and inference cost
- retrieval is easier to budget and compress
- retrieval enables trust controls and document-level screening
- security work shows that unstructured long context also enlarges the attack surface

### Common memory compression techniques

- selective retrieval rather than full-history inclusion
- structured summaries instead of raw traces
- bounded working sets
- cache-aware runtime allocation
- subgoal ranking and planner state rather than storing everything verbatim

### Recommended architecture

- Working memory:
  - capped prompt window
  - recent task state
  - current tool results
- Episodic memory:
  - SQLite-backed event log
  - compact summaries of failures and successful patterns
- Semantic memory:
  - curated domain corpus
  - retrieval index over approved documents
- Procedural memory:
  - stored tool policies
  - prompt/data isolation rules
  - regression suites and evaluation prompts
- Runtime memory:
  - explicit KV-cache budget
  - dynamic allocation
  - eviction based on task/session policy

## Section 4 — Context Poisoning

### Most common attacks

- prompt injection
- indirect prompt injection through retrieved or tool-supplied content
- retrieval poisoning
- blocker-document jamming
- tool misuse through untrusted content
- long-context contamination

### Less-supported attacks in this corpus

- memory poisoning is adjacent but not directly covered as strongly as prompt and retrieval poisoning
- SQL injection is relevant to production systems, but it is not a core research theme in the reviewed set

### Most common defenses

1. Structured prompt/data separation
2. Boundary-aware evaluation benchmarks
3. Retrieval and ingestion controls
4. Instruction-priority rules
5. Frontend filtering and schema validation
6. Replay-style adversarial regression tests

### Defense ranking

| Defense | Effectiveness | Implementation Difficulty | Suitability for Edge Deployment | Notes |
|---|---|---:|---|---|
| Structured prompt/data separation | High | Medium | High | Strongest direct pattern in the reviewed defensive papers. |
| Retrieval corpus curation and provenance checks | High | Medium | High | Especially important for local RAG systems. |
| Regression benchmarks for injection attacks | High | Medium | High | Low runtime cost, strong quality gate. |
| Instruction-priority policies | Medium-High | Medium | High | Useful at the application boundary even without model retraining. |
| Model-side defense tuning | Medium-High | High | Medium | Effective, but harder to maintain locally. |
| Large-context heuristics only | Low | Low | Medium | Not sufficient according to the reviewed security papers. |

## Section 5 — Production Readiness

| Idea | Status | Why |
|---|---|---|
| RAG | 🟢 Production Ready | Strong fit for domain grounding, but only with retrieval hygiene and injection testing. |
| QLoRA | 🟡 Worth Prototyping | Important adjacent technique, but not directly validated by this reviewed set. |
| LoRA / PEFT / DoRA-style updates | 🟢 Production Ready | Best-supported path for bounded updates on constrained hardware. |
| Online continual learning | 🟡 Worth Prototyping | Feasible, but the corpus shows strong systems constraints and safety concerns. |
| Experience replay | 🟢 Production Ready | Well aligned with evaluator loops, regression testing, and safer update workflows. |
| EWC | 🔴 Research Only | Not materially supported by the reviewed corpus as a near-term engineering direction. |
| Long-term memory | 🟡 Worth Prototyping | Valuable, but it must be structured and retrieval-based rather than raw-context accumulation. |
| Reflection | 🟡 Worth Prototyping | Helpful in planning/evaluation loops, but inference cost can be high. |
| Multi-agent memory | 🔴 Research Only | Not supported strongly enough in this set for immediate deployment. |
| Context isolation | 🟢 Production Ready | One of the clearest repeated best practices in the security papers. |
| XML tagging / channel separation | 🟢 Production Ready | Cheap and practical implementation of context isolation. |
| Pydantic validation | 🟢 Production Ready | Not the focus of the papers, but directly supports structured tool boundaries. |
| Human approval | 🟢 Production Ready | Best fit for adapter promotion and high-risk workflow approval. |
| Regression testing | 🟢 Production Ready | Strongly supported by the benchmark-oriented papers. |
| Failure replay | 🟢 Production Ready | Closely aligned with safer continual improvement loops. |
| Vector databases | 🟡 Worth Prototyping | Useful for semantic retrieval, but SQLite plus embeddings may be enough initially. |

## Section 6 — Engineering Trade-offs

### RAG vs Continual Fine-tuning

| Dimension | RAG | Continual Fine-tuning |
|---|---|---|
| Advantages | Fast knowledge refresh, domain grounding, easier rollback | Can internalize patterns and reduce retrieval dependency |
| Disadvantages | Retrieval poisoning risk, retrieval latency, corpus maintenance | Forgetting risk, update complexity, harder rollback |
| Resource Requirements | Storage, indexing, retrieval compute | Training pipeline, adapter storage, validation |
| Deployment Difficulty | Medium | High |
| Production Suitability | High | Medium for offline PEFT, Low for unrestricted online updates |

### Large Context vs Memory Retrieval

| Dimension | Large Context | Memory Retrieval |
|---|---|---|
| Advantages | Simpler to prototype, less infrastructure | More scalable, more controllable, easier to compress |
| Disadvantages | Higher latency and memory pressure, larger attack surface | Requires indexing, scoring, and memory policies |
| Resource Requirements | More runtime memory and KV cache | More storage and retrieval logic |
| Deployment Difficulty | Low-Medium | Medium |
| Production Suitability | Medium | High |

### SQLite vs Vector Database

| Dimension | SQLite | Vector Database |
|---|---|---|
| Advantages | Simple, local, deterministic, low overhead | Better semantic lookup at scale |
| Disadvantages | Weak semantic search without augmentation | More moving parts and operational complexity |
| Resource Requirements | Very low | Medium |
| Deployment Difficulty | Low | Medium |
| Production Suitability | High for first version | Medium-High when corpus size and semantic recall needs grow |

### LoRA / DoRA vs Full Fine-tuning

| Dimension | LoRA / DoRA | Full Fine-tuning |
|---|---|---|
| Advantages | Lower memory cost, safer rollout, easier versioning | Maximum learning capacity |
| Disadvantages | May leave some performance on the table | Expensive, risky, difficult on edge hardware |
| Resource Requirements | Medium | High |
| Deployment Difficulty | Medium | High |
| Production Suitability | High | Low for edge deployment |

### Replay vs Online Learning

| Dimension | Replay | Online Learning |
|---|---|---|
| Advantages | Safer, testable, auditable | More immediate adaptation |
| Disadvantages | Slower improvement loop | Forgetting risk, instability, operational risk |
| Resource Requirements | Medium | Medium-High |
| Deployment Difficulty | Medium | High |
| Production Suitability | High | Low-Medium |

### Cloud vs Edge

| Dimension | Cloud | Edge |
|---|---|---|
| Advantages | More compute, easier retraining, larger models | Lower latency, privacy, offline availability |
| Disadvantages | Connectivity dependency, privacy concerns | Tight memory and power budgets |
| Resource Requirements | High centralized resources | Tight local resource management |
| Deployment Difficulty | Medium | High |
| Production Suitability | High for training and evaluation | High for bounded inference and controlled retrieval |

## Section 7 — Recommended Architecture

### Recommended system

For NVIDIA Jetson Orin Nano + Phi-4-mini + FastAPI + local inference + PDF ingestion + SQL querying + CSV analysis + water utility workflows:

```mermaid
flowchart TD
    U["User / Analyst"] --> API["FastAPI Service"]
    API --> ORCH["Task Orchestrator"]
    ORCH --> WM["Working Memory Buffer"]
    ORCH --> RET["Retrieval Layer"]
    ORCH --> TOOLS["Tool Layer"]
    ORCH --> LLM["Phi-4-mini Local Inference"]
    RET --> SEM["Semantic Memory / Approved Corpus"]
    RET --> EP["Episodic Memory / Failure Replay Store"]
    TOOLS --> PDF["PDF Ingestion + Chunking"]
    TOOLS --> SQL["SQLite / Structured Data Access"]
    TOOLS --> CSV["CSV Analysis"]
    LLM --> EVAL["Evaluator / Regression Checks"]
    EVAL --> HIL["Human Approval Gate"]
    HIL --> ADAPT["Offline PEFT Update Pipeline"]
    ADAPT --> LLM
    ORCH --> SEC["Context Isolation + Input Validation"]
    RET --> SEC
    TOOLS --> SEC
```

### Component rationale

- `FastAPI Service`
  - clean API boundary for local tools and domain workflows
  - easy place to enforce validation and policy checks

- `Task Orchestrator`
  - routes between inference, retrieval, and tools
  - keeps prompt construction small and explicit

- `Working Memory Buffer`
  - holds only current task state, recent tool outputs, and selected evidence
  - prevents uncontrolled context growth

- `Retrieval Layer`
  - preferred mechanism for domain grounding
  - should pull from approved corpus only

- `Semantic Memory`
  - approved PDFs, extracted facts, utility procedures, regulations, and asset references
  - supports water utility domain grounding

- `Episodic Memory`
  - failure cases, operator corrections, high-value prior traces
  - used for replay and regression, not blindly injected every time

- `Tool Layer`
  - PDF parsing
  - SQLite querying
  - CSV analysis
  - strongly typed outputs to reduce attack surface

- `Phi-4-mini Local Inference`
  - bounded, local, privacy-preserving inference target
  - should not be retrained continuously on-device

- `Evaluator / Regression Checks`
  - replay known failure cases
  - test prompt injection cases
  - verify task outputs before adapter promotion

- `Human Approval Gate`
  - required before model or policy changes are promoted
  - especially important for water utility workflows

- `Offline PEFT Update Pipeline`
  - use curated failures and approved examples
  - generate adapter updates outside the live critical path

- `Context Isolation + Input Validation`
  - separate instructions from retrieved content
  - validate tool outputs
  - minimize injection risk at the boundary

## Section 8 — Biggest Insights

- The biggest surprise is how consistently the papers treat memory and retrieval as system-design problems rather than prompt-design problems.
- Another strong pattern is that better behavior often comes from search, replay, and evaluation loops before weight updates.
- Nearly every paper implicitly or explicitly argues for boundedness:
  - bounded context
  - bounded updates
  - bounded memory
  - bounded trust
- The most promising directions are:
  - PEFT-based offline updates
  - replay-driven regression loops
  - structured memory layers
  - context isolation at the application boundary
  - retrieval hygiene and poisoning-aware evaluation
- The techniques most likely to become standard over the next few years are:
  - retrieval-first domain grounding
  - explicit prompt/data separation
  - regression suites for injection and tool misuse
  - adapter-based model refreshes
  - explicit runtime KV-cache management

## Section 9 — Executive Recommendations

### High Priority

- Implement retrieval-first grounding over an approved utility-domain corpus.
- Build structured context isolation between system instructions, user input, retrieved text, and tool outputs.
- Use SQLite-backed episodic and semantic memory before introducing a heavier vector stack.
- Add regression testing for prompt injection, indirect prompt injection, and retrieval poisoning.
- Use replay plus human review for improvement loops.

### Medium Priority

- Prototype adapter-based offline updates using PEFT or DoRA-style methods.
- Prototype a lightweight planner/evaluator loop for complex workflows.
- Add semantic retrieval indexing if SQLite-only retrieval is not sufficient.

### Low Priority

- Full online continual learning on-device.
- Multi-agent memory systems.
- Large-context-only strategies as a primary architecture.

### What to implement immediately

- FastAPI orchestration
- local Phi-4-mini inference
- PDF ingestion
- SQLite + retrieval layer
- context isolation
- failure replay harness
- basic human approval flow

### What to prototype

- PEFT adapter refresh workflow
- planner/evaluator loop
- vector-enhanced semantic retrieval

### What to postpone

- autonomous online learning
- full-scale continual fine-tuning
- complex multi-agent coordination

### What to avoid

- unbounded context growth
- direct trust in retrieved text
- continuous self-updating without replay and approval
- full fine-tuning on Jetson as a routine update path

### Additional research still needed

- direct peer-reviewed comparisons of RAG versus adapter updates on small edge LMs
- better evidence for safe memory poisoning defenses
- benchmarked continual learning methods specifically on SLMs like Phi-4-mini
- deployment-specific studies on Jetson-class hardware under realistic agent workloads

## Key Takeaways for Engineering Managers

- Treat the system as retrieval-and-memory first, not as a continuously retrained model.
- Use Phi-4-mini locally for bounded inference, and keep the live runtime simple.
- Store knowledge externally in approved semantic memory and retrieve only what is needed.
- Keep a separate episodic store for failures, corrections, and regression cases.
- If weights need to change, use PEFT-style offline adapter updates rather than full fine-tuning.
- Do not rely on larger context windows to solve memory or quality problems.
- Prompt injection and retrieval poisoning are not theoretical; they should be assumed in production.
- Enforce context isolation structurally, not just through prompt wording.
- Build regression testing for prompt injection, indirect injection, and retrieval poisoning before shipping.
- Start with SQLite plus explicit schemas and validation; add a vector database only when recall needs justify it.
- For next-week execution, the best path is:
  - local inference
  - approved document retrieval
  - structured tool access
  - replay-driven evaluation
  - human-gated adapter refreshes
