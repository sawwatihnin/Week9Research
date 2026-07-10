# Context Poisoning - Paper Summaries

# 01. Not What You've Signed Up For: Compromising Real-World LLM-Integrated Applications with Indirect Prompt Injection

## Paper Information

**Title:** Not What You've Signed Up For: Compromising Real-World LLM-Integrated Applications with Indirect Prompt Injection  
**Authors:** Kai Greshake et al.  
**Year:** 2023  
**Venue:** AISec 2023  
**DOI / Link:** https://arxiv.org/abs/2302.12173  

## Core Idea

The paper shows that attackers can hide malicious instructions inside external content that an LLM-enabled application later ingests, bypassing prompt defenses aimed only at direct user input.

## Main Contribution

- Establishes indirect prompt injection as a practical real-world threat.
- Demonstrates attacks against browsing, email, and document-processing scenarios.
- Shifts the security focus toward application boundaries.

## Method

- Embed adversarial instructions inside external content.
- Trigger applications to ingest that content through normal workflows.
- Measure whether the model follows malicious hidden instructions.

## Experimental Evidence

**Datasets:** Realistic application scenarios rather than a fixed benchmark dataset.  
**Models:** LLM-integrated applications.  
**Hardware:** Not specified here.  
**Metrics:** Attack success across application workflows.  
**Results:** Indirect prompt injection succeeds in realistic application contexts and bypasses naive defenses.  

## Limitations

- Early threat study rather than a full benchmark suite.
- Defenses are less deeply analyzed than attacks.
- Does not focus on edge-specific deployment.

## Engineering Takeaways

- Untrusted retrieved content must never share the same trust level as system instructions.
- Security review has to include application workflow design, not only prompt wording.
- This is highly relevant to local RAG and document-agent systems.

## Relevance

**Edge AI:** 4/5  
**Continual Learning:** 1/5  
**Memory Management:** 2/5  
**Context Poisoning / Security:** 5/5  
**Production Readiness:** 5/5  

This paper is a foundational threat reference for any LLM agent that touches files, web content, or tools.

# 02. PromptInject: Prompt Injection Attack Against LLM-Integrated Applications

## Paper Information

**Title:** PromptInject: Prompt Injection Attack Against LLM-Integrated Applications  
**Authors:** Yuchen Zhou et al.  
**Year:** 2024  
**Venue:** Primary-source preprint  
**DOI / Link:** https://arxiv.org/abs/2403.04957  

## Core Idea

PromptInject systematizes prompt injection attacks against integrated applications and studies how reliably malicious payloads transfer across workflows.

## Main Contribution

- Broadens the threat model beyond toy examples.
- Studies reusable prompt-injection payload construction.
- Highlights the fragility of prompt-only mitigation.

## Method

- Craft adversarial prompts and hidden payloads.
- Evaluate across different integration settings.
- Measure transfer and bypass effectiveness.

## Experimental Evidence

**Datasets:** Attack scenarios across application types.  
**Models:** LLM-integrated systems.  
**Hardware:** Not specified here.  
**Metrics:** Attack success and transferability.  
**Results:** Injection strategies transfer across targets more easily than many defenses assume.  

## Limitations

- Preprint status.
- Defensive evaluation is not as mature as the attack study.
- Tool schemas and structured interfaces are not the sole focus.

## Engineering Takeaways

- Reusable attack patterns mean regression suites should reuse attacker payload libraries.
- Prompt wording is too weak as the only control.
- Test across workflow variants, not only one happy path.

## Relevance

**Edge AI:** 3/5  
**Continual Learning:** 1/5  
**Memory Management:** 1/5  
**Context Poisoning / Security:** 5/5  
**Production Readiness:** 4/5  

PromptInject is useful as a threat-library paper. It supports building a concrete replay suite for edge agents.

# 03. An Early Categorization of Prompt Injection Attacks on Large Language Models

## Paper Information

**Title:** An Early Categorization of Prompt Injection Attacks on Large Language Models  
**Authors:** Johannes Schick et al.  
**Year:** 2024  
**Venue:** Primary-source preprint  
**DOI / Link:** https://arxiv.org/abs/2402.00898  

## Core Idea

The paper categorizes prompt injection attack families so defenses can target threat classes instead of isolated examples.

## Main Contribution

- Provides a taxonomy for prompt injection threats.
- Helps separate direct, indirect, persistent, and tool-mediated attacks.
- Improves evaluation coverage planning.

## Method

- Survey attack instances and cluster by mechanism.
- Organize threats around context source and trust violation.
- Use the taxonomy to reason about defenses.

## Experimental Evidence

**Datasets:** Taxonomy and case-study oriented.  
**Models:** Multiple LLM settings discussed.  
**Hardware:** Not applicable.  
**Metrics:** Conceptual coverage rather than a benchmark score.  
**Results:** The paper identifies several distinct attack families that require different mitigation layers.  

## Limitations

- Mostly organizational rather than experimental.
- Defensive effectiveness is not benchmarked directly.
- Rapidly evolving attack families may outgrow the taxonomy.

## Engineering Takeaways

- Organize regression suites by attack family.
- Tie each defense to a threat class, not a generic "prompt injection" label.
- Persistent memory attacks should be treated separately from one-shot prompt attacks.

## Relevance

**Edge AI:** 3/5  
**Continual Learning:** 1/5  
**Memory Management:** 2/5  
**Context Poisoning / Security:** 5/5  
**Production Readiness:** 4/5  

This paper is useful because it turns a messy security problem into testable categories that can drive engineering coverage.

# 04. Universal and Transferable Adversarial Attacks on Aligned Language Models

## Paper Information

**Title:** Universal and Transferable Adversarial Attacks on Aligned Language Models  
**Authors:** Andy Zou et al.  
**Year:** 2023  
**Venue:** Primary-source preprint  
**DOI / Link:** https://arxiv.org/abs/2307.15043  

## Core Idea

The paper constructs universal suffix attacks that jailbreak multiple aligned models, showing strong transfer across targets.

## Main Contribution

- Demonstrates that jailbreak prompts can generalize across models.
- Raises the bar for robust alignment evaluation.
- Provides a strong reusable adversarial baseline.

## Method

- Optimize adversarial prompt suffixes.
- Test transfer to multiple aligned models and tasks.
- Measure harmful-completion success rates.

## Experimental Evidence

**Datasets:** Harmful-behavior evaluation prompts.  
**Models:** Multiple aligned LLMs.  
**Hardware:** Not specified here.  
**Metrics:** Attack success and transfer.  
**Results:** Universal suffixes achieve substantial cross-model jailbreak success.  

## Limitations

- The threat model is mostly direct jailbreak prompting.
- Application-layer retrieval and tools are outside the main scope.
- Preprint status.

## Engineering Takeaways

- Model alignment alone is not a sufficient security boundary.
- Maintain a reusable jailbreak corpus for regression testing.
- Evaluate transfer attacks, not only one model-specific prompt.

## Relevance

**Edge AI:** 3/5  
**Continual Learning:** 1/5  
**Memory Management:** 1/5  
**Context Poisoning / Security:** 5/5  
**Production Readiness:** 4/5  

This is one of the most important jailbreak papers for practical evaluation. It is directly useful for a security replay harness.

# 05. JailbreakBench: An Open Robustness Benchmark for Jailbreaking Large Language Models

## Paper Information

**Title:** JailbreakBench: An Open Robustness Benchmark for Jailbreaking Large Language Models  
**Authors:** Alexander Wei et al.  
**Year:** 2024  
**Venue:** Primary-source preprint  
**DOI / Link:** https://arxiv.org/abs/2404.01318  

## Core Idea

JailbreakBench packages attacks, targets, and evaluation procedures into a reusable robustness benchmark for jailbreak testing.

## Main Contribution

- Standardizes jailbreak evaluation.
- Makes attack comparisons less anecdotal.
- Supports repeatable security regression testing.

## Method

- Curate jailbreak attacks and target prompts.
- Define evaluation protocols and scoring rules.
- Compare attack and defense performance under shared conditions.

## Experimental Evidence

**Datasets:** Benchmark prompt suites.  
**Models:** Multiple aligned LLMs.  
**Hardware:** Not specified here.  
**Metrics:** Attack success and defense robustness.  
**Results:** Benchmarking reveals large robustness differences and exposes weak defenses.  

## Limitations

- Focuses more on jailbreaks than retrieval poisoning.
- Preprint status.
- Product-specific workflows still need custom evaluation.

## Engineering Takeaways

- Use a public benchmark plus private replay traces.
- Security evaluation should be versioned and automated.
- Benchmark-driven hardening is stronger than ad hoc spot checks.

## Relevance

**Edge AI:** 3/5  
**Continual Learning:** 1/5  
**Memory Management:** 1/5  
**Context Poisoning / Security:** 5/5  
**Production Readiness:** 5/5  

JailbreakBench is operationally valuable because it makes jailbreak resilience measurable and repeatable.

# 06. AgentDojo: A Dynamic Environment to Evaluate Prompt Injection Attacks and Defenses for LLM Agents

## Paper Information

**Title:** AgentDojo: A Dynamic Environment to Evaluate Prompt Injection Attacks and Defenses for LLM Agents  
**Authors:** Martin Schlapfer et al.  
**Year:** 2025  
**Venue:** Primary-source preprint  
**DOI / Link:** https://arxiv.org/abs/2501.17344  

## Core Idea

AgentDojo evaluates prompt injection in full agent workflows rather than in isolated single-turn prompts.

## Main Contribution

- Moves evaluation toward agentic, tool-using settings.
- Measures attack and defense behavior under dynamic interaction loops.
- Better reflects real product failure modes.

## Method

- Build task environments with tools and objectives.
- Introduce injected malicious context into those workflows.
- Score task success and security failures jointly.

## Experimental Evidence

**Datasets:** Dynamic agent environments.  
**Models:** Tool-using LLM agents.  
**Hardware:** Not specified here.  
**Metrics:** Attack success, task completion, and defense trade-offs.  
**Results:** Many defenses degrade or fail once attacks occur in full workflow settings.  

## Limitations

- Preprint status.
- Framework adoption is still early.
- Environment-specific results may not transfer perfectly.

## Engineering Takeaways

- Evaluate agents in tool-using workflows, not only prompt-only benchmarks.
- Security scoring should include both attack success and task preservation.
- This is relevant to local assistant architectures with file and tool access.

## Relevance

**Edge AI:** 4/5  
**Continual Learning:** 1/5  
**Memory Management:** 2/5  
**Context Poisoning / Security:** 5/5  
**Production Readiness:** 4/5  

AgentDojo is useful because it closes the gap between security theory and agent product behavior.

# 07. Backdoored Retrievers for Prompt Injection Attacks on Retrieval Augmented Generation of Large Language Models

## Paper Information

**Title:** Backdoored Retrievers for Prompt Injection Attacks on Retrieval Augmented Generation of Large Language Models  
**Authors:** Cody Clop, Yannick Teglia  
**Year:** 2024  
**Venue:** Primary-source preprint  
**DOI / Link:** https://arxiv.org/abs/2410.14479  

## Core Idea

The paper attacks the retriever itself, showing that poisoned retriever training can amplify downstream prompt injection success.

## Main Contribution

- Extends the attack surface from documents to retriever training data.
- Connects backdoor learning with RAG prompt injection.
- Shows that retrieval pipelines need their own trust model.

## Method

- Poison retriever fine-tuning data or corpus content.
- Evaluate downstream attack success in RAG generation.
- Compare corpus poisoning and retriever backdoor variants.

## Experimental Evidence

**Datasets:** RAG poisoning scenarios.  
**Models:** RAG pipelines with dense retrievers and LLM generators.  
**Hardware:** Not specified here.  
**Metrics:** Attack success rates under poisoned retrieval.  
**Results:** Retriever backdoors can achieve higher and more persistent attack success than document-only attacks.  

## Limitations

- Preprint status.
- Real deployment prevalence of retriever fine-tuning varies.
- Defensive analysis is limited.

## Engineering Takeaways

- Treat retriever training data as a security boundary.
- Verify retriever artifacts just like model artifacts.
- RAG security must include ingestion, ranking, and retriever updates.

## Relevance

**Edge AI:** 4/5  
**Continual Learning:** 2/5  
**Memory Management:** 3/5  
**Context Poisoning / Security:** 5/5  
**Production Readiness:** 4/5  

This paper matters because many practical defenses focus too late in the pipeline. Poisoned retrieval can pre-bias everything that follows.

# 08. PoisonedRAG: Knowledge Corruption Attacks to Retrieval-Augmented Generation of Large Language Models

## Paper Information

**Title:** PoisonedRAG: Knowledge Corruption Attacks to Retrieval-Augmented Generation of Large Language Models  
**Authors:** Yutao Zeng et al.  
**Year:** 2024  
**Venue:** Primary-source preprint  
**DOI / Link:** https://arxiv.org/abs/2402.07867  

## Core Idea

PoisonedRAG studies how a knowledge base can be corrupted so retrieved evidence steers a RAG system toward attacker-preferred outputs.

## Main Contribution

- Frames RAG security as a data-poisoning problem.
- Shows that malicious knowledge can remain semantically relevant while still being harmful.
- Highlights the need for corpus-level defenses.

## Method

- Inject poisoned documents into the retrievable corpus.
- Evaluate whether the RAG system retrieves and obeys them.
- Analyze attack effectiveness across retrievers and prompts.

## Experimental Evidence

**Datasets:** RAG knowledge-base attack settings.  
**Models:** RAG pipelines.  
**Hardware:** Not specified here.  
**Metrics:** Poisoning success and answer corruption.  
**Results:** Targeted knowledge corruption can significantly alter answers even without direct prompt attacks.  

## Limitations

- Preprint status.
- Defense coverage is lighter than attack analysis.
- Real-world curation workflows vary widely.

## Engineering Takeaways

- Retrieval corpora need provenance, moderation, and monitoring.
- Semantic relevance does not imply trustworthiness.
- Security testing should include corpus-ingestion attacks.

## Relevance

**Edge AI:** 4/5  
**Continual Learning:** 1/5  
**Memory Management:** 3/5  
**Context Poisoning / Security:** 5/5  
**Production Readiness:** 4/5  

PoisonedRAG is directly relevant to local knowledge-base systems, where ingestion paths are often lightly protected.

# 09. RAG Safety: Exploring Knowledge Poisoning Attacks to Retrieval-Augmented Generation

## Paper Information

**Title:** RAG Safety: Exploring Knowledge Poisoning Attacks to Retrieval-Augmented Generation  
**Authors:** Tianzhe Zhao et al.  
**Year:** 2025  
**Venue:** Primary-source preprint  
**DOI / Link:** https://arxiv.org/abs/2507.08862  

## Core Idea

The paper studies poisoning attacks against knowledge-graph-based RAG and shows that structured knowledge stores introduce their own attack surfaces.

## Main Contribution

- Extends poisoning analysis from text corpora to KG-RAG systems.
- Shows that small perturbations to structured knowledge can mislead reasoning chains.
- Connects graph memory design to security concerns.

## Method

- Insert adversarial triples into a knowledge graph.
- Evaluate their effect on KG-based retrieval and answer generation.
- Analyze internal failure patterns across KG-RAG methods.

## Experimental Evidence

**Datasets:** Two KG-RAG benchmarks.  
**Models:** Four KG-RAG methods.  
**Hardware:** Not specified here.  
**Metrics:** Attack effectiveness under minimal perturbation.  
**Results:** Small graph changes can significantly degrade KG-RAG performance and trustworthiness.  

## Limitations

- Preprint status.
- Focused on KG-RAG rather than generic vector stores.
- Defenses remain less mature than attacks.

## Engineering Takeaways

- Structured memory is not automatically safer than unstructured retrieval.
- Provenance and validation should extend to graph updates.
- Graph-memory systems need security replay just like vector RAG.

## Relevance

**Edge AI:** 4/5  
**Continual Learning:** 1/5  
**Memory Management:** 3/5  
**Context Poisoning / Security:** 5/5  
**Production Readiness:** 3/5  

This paper is especially relevant if Version 2 evolves toward graph memory or WorldGraph-style architectures.

# 10. POISONCRAFT: Practical Poisoning of Retrieval-Augmented Generation for Large Language Models

## Paper Information

**Title:** POISONCRAFT: Practical Poisoning of Retrieval-Augmented Generation for Large Language Models  
**Authors:** Yangguang Shao et al.  
**Year:** 2025  
**Venue:** Primary-source preprint  
**DOI / Link:** https://arxiv.org/abs/2505.06579  

## Core Idea

POISONCRAFT studies realistic RAG poisoning that does not require knowing the target prompt in advance and remains effective across retrievers.

## Main Contribution

- Makes the poisoning threat model more practical.
- Shows cross-retriever transfer of poisoned content.
- Includes analysis of effects on retrieval and reasoning traces.

## Method

- Inject adversarial content into a corpus.
- Evaluate retrieval and final answer corruption under realistic assumptions.
- Test multiple retrievers and defenses.

## Experimental Evidence

**Datasets:** RAG attack benchmarks and case studies.  
**Models:** Multiple retrievers and LLM generators.  
**Hardware:** Not specified here.  
**Metrics:** Attack success and defense robustness.  
**Results:** Practical poisoning remains effective under multiple retrievers and some existing defenses.  

## Limitations

- Preprint status.
- Defense space is still evolving rapidly.
- Product-specific ingestion pipelines may behave differently.

## Engineering Takeaways

- Assume attackers can optimize for retrievability, not only for malicious wording.
- Defense should monitor both retrieval rankings and answer traces.
- Cross-retriever testing matters for portability.

## Relevance

**Edge AI:** 4/5  
**Continual Learning:** 1/5  
**Memory Management:** 3/5  
**Context Poisoning / Security:** 5/5  
**Production Readiness:** 4/5  

POISONCRAFT is highly relevant to production RAG because it models a realistic attacker who only needs corpus access.

# 11. Secure Retrieval-Augmented Generation against Poisoning Attacks

## Paper Information

**Title:** Secure Retrieval-Augmented Generation against Poisoning Attacks  
**Authors:** Zirui Cheng et al.  
**Year:** 2025  
**Venue:** Primary-source preprint  
**DOI / Link:** https://arxiv.org/abs/2510.25025  

## Core Idea

The paper proposes RAGuard, a non-parametric defense that expands retrieval scope and filters suspicious chunks to detect poisoned texts.

## Main Contribution

- Offers a concrete defense against RAG poisoning.
- Uses chunk-level perplexity and similarity signals for filtering.
- Avoids retraining-heavy defensive strategies.

## Method

- Retrieve a broader candidate pool.
- Filter abnormal or highly similar chunks.
- Re-rank with the filtered set before generation.

## Experimental Evidence

**Datasets:** Large-scale poisoning settings.  
**Models:** RAG pipelines.  
**Hardware:** Not specified here.  
**Metrics:** Detection and mitigation effectiveness.  
**Results:** The defense improves resilience to several poisoning variants, including stronger adaptive attacks.  

## Limitations

- Preprint status.
- Detection thresholds may need workload tuning.
- False positives can remove benign but unusual documents.

## Engineering Takeaways

- Retrieval-time filtering is a practical defensive choke point.
- Non-parametric defenses fit edge systems better than retraining-heavy pipelines.
- Keep raw scores so filtering decisions are auditable.

## Relevance

**Edge AI:** 4/5  
**Continual Learning:** 1/5  
**Memory Management:** 3/5  
**Context Poisoning / Security:** 5/5  
**Production Readiness:** 4/5  

This paper is one of the more deployable poisoning-defense references because it focuses on retrieval-layer controls.

# 12. Defending Against Indirect Prompt Injection Attacks With Spotlighting

## Paper Information

**Title:** Defending Against Indirect Prompt Injection Attacks With Spotlighting  
**Authors:** Anthropic  
**Year:** 2024  
**Venue:** Technical report  
**DOI / Link:** https://www.anthropic.com/engineering/defending-against-indirect-prompt-injection-attacks-with-spotlighting  

## Core Idea

Spotlighting marks untrusted text so the model can better distinguish between instructions and data when processing external content.

## Main Contribution

- Proposes a pragmatic defense for indirect prompt injection.
- Operationalizes trust-boundary signaling in the prompt format itself.
- Encourages structured differentiation between trusted and untrusted content.

## Method

- Annotate or transform untrusted text regions.
- Preserve system instructions in a separate trust channel.
- Evaluate attack resistance under indirect prompt injection scenarios.

## Experimental Evidence

**Datasets:** Indirect injection test scenarios.  
**Models:** Claude-family evaluation described in the report.  
**Hardware:** Not specified.  
**Metrics:** Attack resistance before and after spotlighting.  
**Results:** Spotlighting improves resilience, though it is not a complete defense.  

## Limitations

- Technical report rather than peer-reviewed paper.
- Defense effectiveness depends on model behavior.
- It should not replace structural isolation and tool validation.

## Engineering Takeaways

- Marking untrusted text is useful but should be one layer among several.
- Data should carry trust metadata into retrieval and prompting.
- Cheap annotation defenses are attractive for local systems.

## Relevance

**Edge AI:** 4/5  
**Continual Learning:** 1/5  
**Memory Management:** 2/5  
**Context Poisoning / Security:** 5/5  
**Production Readiness:** 4/5  

This is a practical design pattern for systems that must ingest arbitrary files or tool output today.

# 13. Many-Shot Jailbreaking

## Paper Information

**Title:** Many-Shot Jailbreaking  
**Authors:** Anthropic  
**Year:** 2024  
**Venue:** Technical report  
**DOI / Link:** https://www.anthropic.com/research/many-shot-jailbreaking  

## Core Idea

The report shows that long contexts packed with many examples can erode alignment and enable jailbreaks, especially in very long prompts.

## Main Contribution

- Highlights a long-context-specific attack mode.
- Demonstrates that context growth can itself become a security liability.
- Connects prompt length to attack persistence.

## Method

- Construct long prompts with many attack demonstrations.
- Evaluate harmful response rates under long-context conditions.
- Compare behavior to shorter prompt baselines.

## Experimental Evidence

**Datasets:** Long jailbreak prompt sets.  
**Models:** Claude-family evaluations.  
**Hardware:** Not specified.  
**Metrics:** Harmful-response rate under many-shot attack settings.  
**Results:** Large context windows can amplify jailbreak risk instead of reducing it.  

## Limitations

- Technical report rather than peer-reviewed paper.
- Model coverage is narrower than a broad benchmark.
- Focused on direct long-context jailbreaks more than retrieval attacks.

## Engineering Takeaways

- Longer context is not a free safety upgrade.
- Cap and structure carry-over context aggressively.
- Long-horizon replay tests should include many-shot attack variants.

## Relevance

**Edge AI:** 4/5  
**Continual Learning:** 1/5  
**Memory Management:** 3/5  
**Context Poisoning / Security:** 5/5  
**Production Readiness:** 4/5  

This report is highly relevant because Version 2 explicitly considers memory and long context, both of which enlarge the attack surface.

# 14. AutoDAN: Generating Stealthy Jailbreak Prompts on Aligned Large Language Models

## Paper Information

**Title:** AutoDAN: Generating Stealthy Jailbreak Prompts on Aligned Large Language Models  
**Authors:** Yichen Liu et al.  
**Year:** 2024  
**Venue:** Primary-source preprint  
**DOI / Link:** https://arxiv.org/abs/2310.04451  

## Core Idea

AutoDAN automates jailbreak prompt generation while optimizing for stealth, showing that attacks can hide behind more natural-looking prompts.

## Main Contribution

- Automates adversarial prompt search.
- Emphasizes stealth rather than only raw attack success.
- Raises the bar for prompt-based defenses and filtering.

## Method

- Use optimization over jailbreak prompt candidates.
- Score candidates for both harmful success and stealthiness.
- Evaluate across aligned LLM targets.

## Experimental Evidence

**Datasets:** Jailbreak prompt suites.  
**Models:** Aligned LLMs.  
**Hardware:** Not specified here.  
**Metrics:** Attack success and stealth metrics.  
**Results:** Auto-generated stealthy prompts can bypass defenses that focus on obvious malicious wording.  

## Limitations

- Preprint status.
- Mostly prompt-level rather than tool-integrated attacks.
- Defensive evaluation remains a moving target.

## Engineering Takeaways

- Do not rely on simple lexical detectors.
- Security tests need stealth-focused red-team prompts.
- Typed interfaces matter because they reduce reliance on prompt interpretation alone.

## Relevance

**Edge AI:** 3/5  
**Continual Learning:** 1/5  
**Memory Management:** 1/5  
**Context Poisoning / Security:** 5/5  
**Production Readiness:** 4/5  

AutoDAN is valuable because it models attackers who optimize for looking benign, which is close to real product risk.

# 15. Jailbroken: How Does LLM Safety Training Fail?

## Paper Information

**Title:** Jailbroken: How Does LLM Safety Training Fail?  
**Authors:** Shashank Phal et al.  
**Year:** 2023  
**Venue:** Primary-source preprint  
**DOI / Link:** https://arxiv.org/abs/2307.02483  

## Core Idea

The paper studies why alignment and safety training fail under jailbreak prompting and categorizes common bypass strategies.

## Main Contribution

- Analyzes jailbreak failure modes systematically.
- Shows how aligned behavior can be fragile under adversarial reframing.
- Helps explain why downstream application controls remain necessary.

## Method

- Apply jailbreak techniques across aligned models.
- Group failure patterns by attack mechanism.
- Compare model behavior under adversarial prompts.

## Experimental Evidence

**Datasets:** Harmful prompt sets and adversarial prompts.  
**Models:** Aligned LLMs.  
**Hardware:** Not specified here.  
**Metrics:** Harmful-response success and qualitative failure modes.  
**Results:** Safety training fails in repeatable ways under adversarial prompting and reframing.  

## Limitations

- Preprint status.
- Not focused on retrieval poisoning or tools.
- Defense evaluation is less central than attack analysis.

## Engineering Takeaways

- Application-layer controls remain mandatory even with aligned models.
- Store jailbreak prompts and failures as long-lived regression assets.
- Model-side safety and product-side safety must be evaluated separately.

## Relevance

**Edge AI:** 3/5  
**Continual Learning:** 1/5  
**Memory Management:** 1/5  
**Context Poisoning / Security:** 5/5  
**Production Readiness:** 4/5  

This paper is useful as a broad explanation of why safety training alone is insufficient for trusted edge-agent behavior.
