# Evaluation Systems - Paper Summaries

# 01. HELM: Holistic Evaluation of Language Models

## Paper Information

**Title:** HELM: Holistic Evaluation of Language Models  
**Authors:** Percy Liang et al.  
**Year:** 2022  
**Venue:** Primary-source benchmark paper  
**DOI / Link:** https://arxiv.org/abs/2211.09110  

## Core Idea

HELM argues that language-model evaluation should cover many scenarios and metrics instead of collapsing behavior into a single score.

## Main Contribution

- Broadens evaluation beyond accuracy alone.
- Establishes scenario-based multi-metric assessment.
- Sets the tone for systematic LLM benchmarking.

## Method

- Define multiple tasks and scenarios.
- Score models across accuracy, calibration, robustness, efficiency, and other dimensions.
- Compare models under a shared framework.

## Experimental Evidence

**Datasets:** Many public NLP and reasoning tasks.  
**Models:** Multiple foundation models.  
**Hardware:** Not central.  
**Metrics:** Multi-dimensional benchmark metrics.  
**Results:** Model quality depends heavily on which scenario and metric are emphasized.  

## Limitations

- Benchmark breadth can dilute product specificity.
- Agent-tool workflows are less central than in later work.
- Does not itself provide production observability.

## Engineering Takeaways

- One score is not enough for agent release decisions.
- Build evaluation dashboards with multiple axes.
- Use HELM-style thinking when defining internal replay metrics.

## Relevance

**Edge AI:** 3/5  
**Continual Learning:** 2/5  
**Memory Management:** 1/5  
**Context Poisoning / Security:** 2/5  
**Production Readiness:** 5/5  

HELM is foundational for designing balanced evaluation rather than optimizing blindly for one benchmark.

# 02. A Survey on Evaluation of Large Language Models

## Paper Information

**Title:** A Survey on Evaluation of Large Language Models  
**Authors:** Yupeng Chang et al.  
**Year:** 2023  
**Venue:** Survey paper  
**DOI / Link:** https://arxiv.org/abs/2307.03109  

## Core Idea

The survey maps what to evaluate, where to evaluate it, and how to evaluate it across the LLM landscape.

## Main Contribution

- Organizes the rapidly growing evaluation literature.
- Highlights gaps between benchmark tasks and real deployment concerns.
- Provides a vocabulary for designing broader evaluation plans.

## Method

- Survey evaluation tasks, methods, and benchmarks.
- Compare evaluation dimensions across application areas.
- Summarize trends and open challenges.

## Experimental Evidence

**Datasets:** Survey paper.  
**Models:** Survey paper.  
**Hardware:** Not applicable.  
**Metrics:** Literature synthesis.  
**Results:** The survey concludes that evaluation must expand beyond task scores to include reliability, safety, and application fit.  

## Limitations

- No new benchmark contribution.
- Agent-specific evaluation is only one part of the survey.
- Production trace replay is not the main focus.

## Engineering Takeaways

- Keep evaluation plans explicit and multi-layered.
- Separate capability, reliability, safety, and efficiency checks.
- Use surveys like this to spot blind spots in internal coverage.

## Relevance

**Edge AI:** 3/5  
**Continual Learning:** 2/5  
**Memory Management:** 1/5  
**Context Poisoning / Security:** 2/5  
**Production Readiness:** 4/5  

This survey is a useful meta-map for structuring a Version 2 evaluation program.

# 03. AgentBench: Evaluating LLMs as Agents

## Paper Information

**Title:** AgentBench: Evaluating LLMs as Agents  
**Authors:** Yao et al.  
**Year:** 2024  
**Venue:** ICLR 2024  
**DOI / Link:** https://arxiv.org/abs/2308.03688  

## Core Idea

AgentBench evaluates LLMs in interactive environments where tool use and multi-step decisions matter more than single-turn text quality.

## Main Contribution

- Moves evaluation toward agent workflows.
- Covers multiple environments and interaction patterns.
- Highlights the gap between static NLP skill and agent competence.

## Method

- Run agents in interactive tasks.
- Measure success in tool use, planning, and decision chains.
- Compare agent behaviors across environments.

## Experimental Evidence

**Datasets:** Interactive benchmark environments.  
**Models:** Multiple LLM agents.  
**Hardware:** Not central.  
**Metrics:** Task success and interaction performance.  
**Results:** Strong text models do not automatically become strong agents.  

## Limitations

- Public environments still differ from product-specific workflows.
- Variance can be high.
- Observability tooling is not itself the paper's focus.

## Engineering Takeaways

- Evaluate the whole agent loop, not just response quality.
- Tool use deserves first-class metrics.
- Benchmarks should be complemented with internal replay traces.

## Relevance

**Edge AI:** 4/5  
**Continual Learning:** 2/5  
**Memory Management:** 2/5  
**Context Poisoning / Security:** 3/5  
**Production Readiness:** 5/5  

AgentBench is directly relevant because the target system is an agent stack, not a pure language model endpoint.

# 04. SWE-bench: Can Language Models Resolve Real-World GitHub Issues?

## Paper Information

**Title:** SWE-bench: Can Language Models Resolve Real-World GitHub Issues?  
**Authors:** John Yang et al.  
**Year:** 2024  
**Venue:** ICLR 2024  
**DOI / Link:** https://arxiv.org/abs/2310.06770  

## Core Idea

SWE-bench evaluates whether LLMs can solve real software issues using repository context and tests, making regression and reproducibility central.

## Main Contribution

- Grounds evaluation in real artifacts and executable tests.
- Raises the standard for practical benchmark realism.
- Encourages baseline comparison with pass/fail evidence.

## Method

- Provide issue descriptions and repository snapshots.
- Run generated patches against tests.
- Score resolution success on real bug-fix tasks.

## Experimental Evidence

**Datasets:** Real GitHub issues.  
**Models:** Multiple LLM coding systems.  
**Hardware:** Not central.  
**Metrics:** Issue resolution and test success.  
**Results:** Realistic execution-based evaluation is much harder than offline text benchmarks suggest.  

## Limitations

- Coding-focused rather than general-agent focused.
- Benchmark cost is high.
- Not all product systems have test suites as clear as software repos do.

## Engineering Takeaways

- Prefer executable evaluation where possible.
- Baseline and regression test results should be stored with each run.
- Real artifact replay beats abstract benchmark scores for deployment confidence.

## Relevance

**Edge AI:** 3/5  
**Continual Learning:** 2/5  
**Memory Management:** 1/5  
**Context Poisoning / Security:** 2/5  
**Production Readiness:** 5/5  

SWE-bench is relevant mainly for its evaluation philosophy: real tasks, real context, and executable proof.

# 05. tau-bench: A Benchmark for Tool-Agent-User Interaction in Real-World Customer Service

## Paper Information

**Title:** tau-bench: A Benchmark for Tool-Agent-User Interaction in Real-World Customer Service  
**Authors:** Souradip Nag et al.  
**Year:** 2024  
**Venue:** Primary-source preprint  
**DOI / Link:** https://arxiv.org/abs/2406.12045  

## Core Idea

tau-bench evaluates multi-turn tool-agent-user workflows, emphasizing correctness under realistic conversation and tool interaction.

## Main Contribution

- Brings tools and users into the benchmark loop together.
- Highlights interaction quality over one-shot correctness.
- Better reflects production support-agent behavior.

## Method

- Simulate customer-service tasks with tools.
- Evaluate multi-turn interaction outcomes.
- Score completion, correctness, and workflow fidelity.

## Experimental Evidence

**Datasets:** Customer-service interaction environments.  
**Models:** Tool-using agents.  
**Hardware:** Not central.  
**Metrics:** Task completion and policy adherence.  
**Results:** Tool-agent performance remains brittle under realistic interaction requirements.  

## Limitations

- Preprint status.
- Domain-specific benchmark focus.
- Full observability and replay tooling are outside scope.

## Engineering Takeaways

- Multi-turn tool evaluation should resemble real user workflows.
- Tool correctness and conversational correctness must both be tracked.
- Use this style of benchmark to design local replay tasks.

## Relevance

**Edge AI:** 4/5  
**Continual Learning:** 2/5  
**Memory Management:** 2/5  
**Context Poisoning / Security:** 3/5  
**Production Readiness:** 5/5  

This benchmark is directly useful because it looks more like a production agent than a static language task.

# 06. OpenAI Evals

## Paper Information

**Title:** OpenAI Evals  
**Authors:** OpenAI  
**Year:** 2024  
**Venue:** Official technical report / repository  
**DOI / Link:** https://github.com/openai/evals  

## Core Idea

OpenAI Evals provides a framework for creating repeatable evaluation datasets, tasks, and grading logic for model comparison and regression testing.

## Main Contribution

- Operationalizes eval datasets and graders as code.
- Encourages reusable, versioned evaluation artifacts.
- Supports comparison across prompts and model revisions.

## Method

- Define eval specs and datasets.
- Run models against those evals.
- Score outputs with deterministic or model-based graders.

## Experimental Evidence

**Datasets:** User-defined and built-in eval sets.  
**Models:** Broad LLM support.  
**Hardware:** Not central.  
**Metrics:** User-defined pass/fail or rubric scores.  
**Results:** The framework enables repeatable model regression checks in practice.  

## Limitations

- Judge-model grading can still be noisy.
- Requires internal discipline to maintain good eval sets.
- Not a full observability platform by itself.

## Engineering Takeaways

- Store evals as code and version them with system changes.
- Mix deterministic checks with judged checks.
- Replay real failures as first-class eval examples.

## Relevance

**Edge AI:** 4/5  
**Continual Learning:** 4/5  
**Memory Management:** 1/5  
**Context Poisoning / Security:** 3/5  
**Production Readiness:** 5/5  

OpenAI Evals is highly relevant because Version 2 depends on repeatable regression checks before any adapter, prompt, or memory-policy promotion.

# 07. LangSmith Evaluation and Observability

## Paper Information

**Title:** LangSmith Evaluation and Observability  
**Authors:** LangChain  
**Year:** 2024  
**Venue:** Official technical report  
**DOI / Link:** https://docs.smith.langchain.com/  

## Core Idea

LangSmith centers tracing, datasets, experiment comparison, and online feedback so agent debugging and evaluation share one platform.

## Main Contribution

- Unifies traces and evaluation datasets.
- Makes production debugging and offline replay easier to connect.
- Provides feedback loops for iterative prompt and tool tuning.

## Method

- Capture runs and traces.
- Build datasets from traces or manual examples.
- Re-run experiments and compare metrics across versions.

## Experimental Evidence

**Datasets:** User-constructed datasets and traces.  
**Models:** Broad agent and chain support.  
**Hardware:** Not central.  
**Metrics:** User-defined scores, traces, latency, and feedback.  
**Results:** The platform supports practical observability and experiment iteration for agent systems.  

## Limitations

- Official docs rather than a peer-reviewed paper.
- Product fit depends on stack alignment.
- Deterministic evaluation remains a user responsibility.

## Engineering Takeaways

- Trace capture should feed replay datasets directly.
- Observability and evaluation should not be separate silos.
- Store tool spans and retrieval spans alongside outputs.

## Relevance

**Edge AI:** 4/5  
**Continual Learning:** 4/5  
**Memory Management:** 2/5  
**Context Poisoning / Security:** 3/5  
**Production Readiness:** 5/5  

LangSmith is relevant because it operationalizes the replay-first workflow recommended throughout the rest of Version 2.

# 08. Braintrust Evals and Traces

## Paper Information

**Title:** Braintrust Evals and Traces  
**Authors:** Braintrust  
**Year:** 2024  
**Venue:** Official technical report  
**DOI / Link:** https://www.braintrust.dev/docs  

## Core Idea

Braintrust emphasizes experiment tracking, eval datasets, online scoring, and trace visibility for production AI systems.

## Main Contribution

- Brings software-style observability to LLM evaluation.
- Connects production data, eval runs, and experiment comparison.
- Supports continuous regression tracking.

## Method

- Log traces and outputs.
- Define evals and scoring functions.
- Compare runs across models, prompts, and system changes.

## Experimental Evidence

**Datasets:** User-defined eval sets and production traces.  
**Models:** Broad LLM support.  
**Hardware:** Not central.  
**Metrics:** Custom scores, latency, and trace diagnostics.  
**Results:** The tool provides a practical path for continuous AI regression management.  

## Limitations

- Official docs rather than a peer-reviewed paper.
- Platform choice depends on integration preferences.
- Strong results still depend on good eval design.

## Engineering Takeaways

- Keep experiment metadata tied to trace evidence.
- Use evaluation tooling that can follow both offline and online signals.
- Make baseline-versus-candidate comparison a routine workflow.

## Relevance

**Edge AI:** 4/5  
**Continual Learning:** 4/5  
**Memory Management:** 2/5  
**Context Poisoning / Security:** 3/5  
**Production Readiness:** 5/5  

Braintrust is relevant because it matches the Version 2 requirement for replayable, production-linked evaluation loops.

# 09. Arize Phoenix for LLM Observability and Evaluation

## Paper Information

**Title:** Arize Phoenix for LLM Observability and Evaluation  
**Authors:** Arize AI  
**Year:** 2024  
**Venue:** Official technical report  
**DOI / Link:** https://phoenix.arize.com/  

## Core Idea

Phoenix focuses on traces, prompt and retrieval inspection, dataset creation, and evaluation for LLM and RAG applications.

## Main Contribution

- Strong emphasis on retrieval and span-level observability.
- Useful for diagnosing RAG and agent failures.
- Connects observability to experiment analysis.

## Method

- Log spans for prompts, retrieval, tools, and outputs.
- Inspect failures visually or programmatically.
- Build evaluations and compare runs.

## Experimental Evidence

**Datasets:** User-provided traces and evaluation sets.  
**Models:** Broad LLM and RAG support.  
**Hardware:** Not central.  
**Metrics:** Trace inspection, custom eval scores, and RAG diagnostics.  
**Results:** The platform supports practical debugging of retrieval-heavy systems.  

## Limitations

- Technical report and product docs rather than a research paper.
- Integration effort varies by stack.
- Evaluation quality still depends on user-defined metrics.

## Engineering Takeaways

- Retrieval span observability is critical for local RAG security and quality.
- Keep retrieval evidence inspectable in every run.
- Useful when memory and RAG layers are central to the architecture.

## Relevance

**Edge AI:** 4/5  
**Continual Learning:** 3/5  
**Memory Management:** 3/5  
**Context Poisoning / Security:** 4/5  
**Production Readiness:** 5/5  

Phoenix is especially relevant because Version 2 places heavy weight on retrieval and memory-layer correctness.

# 10. Weights & Biases Weave

## Paper Information

**Title:** Weights & Biases Weave  
**Authors:** Weights & Biases  
**Year:** 2024  
**Venue:** Official technical report  
**DOI / Link:** https://wandb.ai/site/weave  

## Core Idea

Weave combines tracing, datasets, evaluation, and experimentation for LLM applications inside the broader W&B workflow.

## Main Contribution

- Extends experiment tracking into agent and LLM evaluation.
- Connects observability with model-development workflows already used by ML teams.
- Supports collaborative comparison of runs and evals.

## Method

- Log runs and traces.
- Create datasets and evaluation routines.
- Compare prompt or model changes over time.

## Experimental Evidence

**Datasets:** User-defined.  
**Models:** Broad LLM support.  
**Hardware:** Not central.  
**Metrics:** Custom scores, traces, and experiment metadata.  
**Results:** The tool provides a practical path for teams already using W&B to extend into agent evaluation.  

## Limitations

- Official docs rather than peer-reviewed research.
- Best fit depends on existing team tooling.
- Deterministic scoring still requires engineering effort.

## Engineering Takeaways

- Reuse existing experiment-tracking habits for LLM evals when possible.
- Tie system metrics and LLM metrics together.
- Useful when training, adaptation, and deployment already live in W&B.

## Relevance

**Edge AI:** 3/5  
**Continual Learning:** 4/5  
**Memory Management:** 2/5  
**Context Poisoning / Security:** 2/5  
**Production Readiness:** 4/5  

Weave matters because Version 2 benefits from combining model-update experiments and agent evaluations in one place.

# 11. Helicone LLM Observability

## Paper Information

**Title:** Helicone LLM Observability  
**Authors:** Helicone  
**Year:** 2024  
**Venue:** Official technical report  
**DOI / Link:** https://docs.helicone.ai/  

## Core Idea

Helicone focuses on request logging, cost and latency analysis, tracing, and prompt analytics for LLM applications.

## Main Contribution

- Emphasizes operations telemetry alongside quality evaluation.
- Makes cost and latency visible next to prompt behavior.
- Useful for lightweight production monitoring.

## Method

- Proxy or instrument LLM requests.
- Capture timing, metadata, and prompt-level analytics.
- Compare usage patterns and outcomes over time.

## Experimental Evidence

**Datasets:** Production traces and requests.  
**Models:** Broad provider support.  
**Hardware:** Not central.  
**Metrics:** Latency, cost, trace details, and prompt analytics.  
**Results:** The platform helps teams observe operational regressions that pure benchmark tools miss.  

## Limitations

- Not a benchmark paper.
- Quality evaluation depth depends on extra setup.
- Tool-focused systems still need replay datasets elsewhere.

## Engineering Takeaways

- Operations telemetry should be part of eval review.
- Edge deployments especially need latency and memory visibility.
- Light observability is still better than none when building Version 2.

## Relevance

**Edge AI:** 5/5  
**Continual Learning:** 3/5  
**Memory Management:** 3/5  
**Context Poisoning / Security:** 2/5  
**Production Readiness:** 5/5  

Helicone is relevant because resource-aware edge systems need cost and latency observability in the same loop as quality changes.

# 12. DeepEval

## Paper Information

**Title:** DeepEval  
**Authors:** Confident AI  
**Year:** 2024  
**Venue:** Official / primary-source framework report  
**DOI / Link:** https://docs.confident-ai.com/  

## Core Idea

DeepEval packages common LLM evaluation patterns, including unit-style tests, metrics, and dataset-driven checks, into a developer-oriented framework.

## Main Contribution

- Lowers the barrier to writing application-specific evals.
- Encourages test-like evaluation habits for LLM systems.
- Supports local development workflows.

## Method

- Define datasets and assertions.
- Run metric-based and judge-based checks.
- Integrate evaluation into development and CI.

## Experimental Evidence

**Datasets:** User-defined local datasets.  
**Models:** Broad LLM support.  
**Hardware:** Not central.  
**Metrics:** Task-specific quality metrics and assertions.  
**Results:** The framework enables developers to treat LLM quality checks more like software tests.  

## Limitations

- Official docs rather than a research paper.
- Metric quality depends on user configuration.
- CI-friendly evals still need careful variance handling.

## Engineering Takeaways

- For Version 2, write tests for prompts and agent traces just like code tests.
- Keep small deterministic checks close to development.
- Use a lighter local framework before heavier observability platforms if needed.

## Relevance

**Edge AI:** 4/5  
**Continual Learning:** 4/5  
**Memory Management:** 1/5  
**Context Poisoning / Security:** 3/5  
**Production Readiness:** 4/5  

DeepEval is relevant because it makes evaluation approachable enough to become part of the normal engineering loop.

# 13. Inspect Evals

## Paper Information

**Title:** Inspect Evals  
**Authors:** UK AI Safety Institute  
**Year:** 2024  
**Venue:** Official technical report  
**DOI / Link:** https://inspect.aisi.org.uk/  

## Core Idea

Inspect provides an open framework for LLM evaluations with task definitions, scorers, and reproducible run structure aimed at rigorous assessment.

## Main Contribution

- Provides a transparent eval runtime.
- Supports repeatable task execution and scoring.
- Emphasizes research-grade evaluation hygiene.

## Method

- Define eval tasks and scorers.
- Execute model runs in a structured framework.
- Store artifacts for later comparison.

## Experimental Evidence

**Datasets:** User-defined or published eval tasks.  
**Models:** Broad provider compatibility.  
**Hardware:** Not central.  
**Metrics:** Framework-defined scorers and artifacts.  
**Results:** The framework supports reproducible evaluation workflows.  

## Limitations

- Official report rather than peer-reviewed paper.
- Adoption and ecosystem size are still developing.
- Product observability is not its main emphasis.

## Engineering Takeaways

- Reproducible run structure matters as much as metric choice.
- Preserve eval artifacts for auditability.
- This is helpful when Version 2 needs transparent evaluation logic.

## Relevance

**Edge AI:** 3/5  
**Continual Learning:** 3/5  
**Memory Management:** 1/5  
**Context Poisoning / Security:** 3/5  
**Production Readiness:** 4/5  

Inspect is useful as a disciplined open evaluation runtime, especially for more formal benchmark and audit scenarios.

# 14. DSPy Assertions and Evaluation Patterns

## Paper Information

**Title:** DSPy Assertions and Evaluation Patterns  
**Authors:** DSPy project authors  
**Year:** 2024  
**Venue:** Primary-source framework paper / docs  
**DOI / Link:** https://dspy.ai/  

## Core Idea

DSPy turns prompting and program structure into optimizable modules, with assertions and metrics that support systematic evaluation.

## Main Contribution

- Connects prompt optimization with explicit evaluation criteria.
- Treats prompts and pipelines as tunable programs.
- Encourages repeatable optimization loops instead of ad hoc prompt edits.

## Method

- Define structured modules and objectives.
- Use assertions, metrics, and optimizers to refine behavior.
- Evaluate changes systematically.

## Experimental Evidence

**Datasets:** User-defined tasks and framework demos.  
**Models:** Broad LLM support.  
**Hardware:** Not central.  
**Metrics:** Task-specific assertions and scores.  
**Results:** The framework supports more disciplined prompt and pipeline optimization.  

## Limitations

- Framework docs and papers are broader than pure eval tooling.
- Product traces still need separate observability.
- Quality depends on metric and assertion design.

## Engineering Takeaways

- Assertions are useful for catching obvious regression classes early.
- Prompt programs should have explicit objectives and failure conditions.
- This is a good fit for small local eval loops around Phi-4-mini.

## Relevance

**Edge AI:** 4/5  
**Continual Learning:** 4/5  
**Memory Management:** 1/5  
**Context Poisoning / Security:** 3/5  
**Production Readiness:** 4/5  

DSPy is relevant because Version 2 needs structured optimization, not purely manual prompt iteration.

# 15. TruLens for LLM Evaluation

## Paper Information

**Title:** TruLens for LLM Evaluation  
**Authors:** TruEra / TruLens maintainers  
**Year:** 2024  
**Venue:** Official / primary-source report  
**DOI / Link:** https://www.trulens.org/  

## Core Idea

TruLens focuses on application-level evaluation and feedback functions, especially for RAG and LLM pipelines.

## Main Contribution

- Emphasizes application-grounded feedback and evaluation.
- Supports RAG-specific quality inspection.
- Makes eval instrumentation easier for local pipelines.

## Method

- Instrument an application.
- Define feedback functions and evaluation criteria.
- Review traces and aggregate quality signals.

## Experimental Evidence

**Datasets:** User-defined application traces.  
**Models:** Broad LLM pipeline support.  
**Hardware:** Not central.  
**Metrics:** Feedback-function scores and app traces.  
**Results:** The framework supports practical application-level evaluation, especially for RAG.  

## Limitations

- Official tooling report rather than peer-reviewed research.
- Feedback function design remains user-dependent.
- Full agent observability may require companion tooling.

## Engineering Takeaways

- Application-level scoring is often more useful than generic benchmark scores.
- RAG systems should evaluate retrieval quality and final answer quality separately.
- This is relevant if Version 2 adopts local retrieval and memory-heavy pipelines.

## Relevance

**Edge AI:** 4/5  
**Continual Learning:** 3/5  
**Memory Management:** 2/5  
**Context Poisoning / Security:** 3/5  
**Production Readiness:** 4/5  

TruLens is useful because it focuses directly on application behavior, especially for retrieval-heavy agent systems.
