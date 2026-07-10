# Continual Learning for Edge SLMs - Paper Summaries

# 01. LoRA: Low-Rank Adaptation of Large Language Models

## Paper Information

**Title:** LoRA: Low-Rank Adaptation of Large Language Models  
**Authors:** Edward J. Hu et al.  
**Year:** 2022  
**Venue:** ICLR 2022  
**DOI / Link:** https://arxiv.org/abs/2106.09685  

## Core Idea

LoRA freezes the base model and learns low-rank update matrices, making task adaptation much cheaper than full fine-tuning.

## Main Contribution

- Establishes a strong PEFT baseline for language models.
- Shows that trainable rank-decomposition updates can match or approach full fine-tuning quality.
- Reduces trainable parameter count and optimizer-state cost.

## Method

- Freeze pretrained weights.
- Insert low-rank trainable matrices into target layers.
- Train only adapter parameters while keeping inference overhead low.

## Experimental Evidence

**Datasets:** GLUE, E2E, DART, WebNLG and others.  
**Models:** GPT-2, RoBERTa, DeBERTa, GPT-3 class models.  
**Hardware:** Not specified here.  
**Metrics:** Task accuracy and generation quality.  
**Results:** LoRA achieves competitive quality with far fewer trainable parameters than full fine-tuning.  

## Limitations

- Does not solve forgetting by itself.
- Focuses on adaptation efficiency more than online update control.
- Edge-device deployment is indirect rather than directly benchmarked.

## Engineering Takeaways

- Use LoRA as the default bounded update path for Phi-4-mini.
- Version adapters independently from the base model.
- Pair LoRA with replay evaluation before promotion.

## Relevance

**Edge AI:** 5/5  
**Continual Learning:** 4/5  
**Memory Management:** 2/5  
**Context Poisoning / Security:** 1/5  
**Production Readiness:** 5/5  

LoRA is the practical baseline for lightweight continual improvement. It is highly relevant because it turns model updates into manageable release artifacts.

# 02. Few-Shot Parameter-Efficient Fine-Tuning is Better and Cheaper than In-Context Learning

## Paper Information

**Title:** Few-Shot Parameter-Efficient Fine-Tuning is Better and Cheaper than In-Context Learning  
**Authors:** Mohammad Mahabadi et al.  
**Year:** 2022  
**Venue:** NeurIPS 2022  
**DOI / Link:** https://arxiv.org/abs/2205.05638  

## Core Idea

The paper argues that PEFT can outperform few-shot prompting while using less inference-time compute, with IA3 as a key mechanism.

## Main Contribution

- Introduces a strong PEFT alternative to prompt-only adaptation.
- Shows cost-quality benefits of lightweight learned adaptation over repeated in-context prompting.
- Strengthens the case for parameter-efficient updates in constrained settings.

## Method

- Compare PEFT against few-shot prompting.
- Use learned activation rescaling rather than full weight updates.
- Evaluate across language understanding and generation tasks.

## Experimental Evidence

**Datasets:** Multiple NLP benchmarks.  
**Models:** T-Few / T0-style encoder-decoder models.  
**Hardware:** Not specified here.  
**Metrics:** Accuracy, efficiency, and cost.  
**Results:** PEFT methods, including IA3-style scaling, outperform in-context baselines at lower operational cost.  

## Limitations

- Not designed specifically for edge GPUs.
- Continual multi-stage updates are not the main focus.
- Results depend on task family and model backbone.

## Engineering Takeaways

- Prefer small learned adapters over repeatedly stuffing examples into context.
- IA3-style updates are attractive when VRAM is tight.
- Separate adaptation cost from inference cost during system design.

## Relevance

**Edge AI:** 4/5  
**Continual Learning:** 4/5  
**Memory Management:** 2/5  
**Context Poisoning / Security:** 1/5  
**Production Readiness:** 4/5  

This is a strong operational paper for choosing PEFT over prompt-heavy adaptation. It directly supports small-model edge engineering.

# 03. QLoRA: Efficient Finetuning of Quantized LLMs

## Paper Information

**Title:** QLoRA: Efficient Finetuning of Quantized LLMs  
**Authors:** Tim Dettmers et al.  
**Year:** 2023  
**Venue:** NeurIPS 2023  
**DOI / Link:** https://arxiv.org/abs/2305.14314  

## Core Idea

QLoRA combines 4-bit quantization with low-rank adapters so large models can be fine-tuned using much less memory.

## Main Contribution

- Makes low-memory fine-tuning practical for larger base models.
- Introduces NF4 quantization and memory-saving optimizer strategies.
- Shows competitive instruction-tuning performance with reduced VRAM demand.

## Method

- Quantize the frozen backbone to 4-bit.
- Train LoRA adapters on top of the quantized model.
- Use paged optimizers to reduce memory spikes.

## Experimental Evidence

**Datasets:** Instruction-tuning corpora and evaluation benchmarks.  
**Models:** LLaMA family models.  
**Hardware:** GPU setups with limited memory relative to model size.  
**Metrics:** Instruction-following quality and benchmark performance.  
**Results:** QLoRA preserves strong adaptation quality while drastically lowering memory requirements.  

## Limitations

- Training is still not free on very small edge devices.
- Quantization adds implementation complexity.
- Does not itself manage continual update validation.

## Engineering Takeaways

- Use QLoRA when adapter training memory is the main bottleneck.
- Quantization-aware update pipelines matter for Jetson-adjacent experimentation.
- Evaluate long-run stability across repeated refresh cycles.

## Relevance

**Edge AI:** 5/5  
**Continual Learning:** 4/5  
**Memory Management:** 3/5  
**Context Poisoning / Security:** 1/5  
**Production Readiness:** 5/5  

QLoRA is one of the most relevant papers for constrained-update workflows. It narrows the gap between realistic edge hardware budgets and useful adapter training.

# 04. AdaLoRA: Adaptive Budget Allocation for Parameter-Efficient Fine-Tuning

## Paper Information

**Title:** AdaLoRA: Adaptive Budget Allocation for Parameter-Efficient Fine-Tuning  
**Authors:** Qingru Zhang et al.  
**Year:** 2023  
**Venue:** ICLR 2023  
**DOI / Link:** https://arxiv.org/abs/2303.10512  

## Core Idea

AdaLoRA dynamically reallocates rank budget across layers so limited adapter capacity is used where it matters most.

## Main Contribution

- Replaces fixed-rank LoRA with adaptive importance-aware rank allocation.
- Improves the quality-efficiency trade-off under strict parameter budgets.
- Offers a more principled adapter design for constrained deployment.

## Method

- Start from a larger low-rank budget.
- Score parameter importance during training.
- Prune and reallocate rank to preserve useful adaptation capacity.

## Experimental Evidence

**Datasets:** Standard NLU and NLG benchmarks.  
**Models:** Transformer backbones such as RoBERTa, DeBERTa, and BART/T5 class models.  
**Hardware:** Not specified here.  
**Metrics:** Accuracy versus parameter budget.  
**Results:** Adaptive rank allocation improves performance at similar or smaller update size than fixed-rank LoRA.  

## Limitations

- Adds training-time scheduling complexity.
- Not a full continual-learning framework.
- Hardware-specific deployment results are limited.

## Engineering Takeaways

- When adapter budget is tight, spend it unevenly rather than uniformly.
- Layer importance should inform edge update packaging.
- Adaptive PEFT is useful when storage for multiple adapters is limited.

## Relevance

**Edge AI:** 4/5  
**Continual Learning:** 4/5  
**Memory Management:** 2/5  
**Context Poisoning / Security:** 1/5  
**Production Readiness:** 4/5  

AdaLoRA is useful for edge systems where every adapter megabyte matters. It strengthens the PEFT branch of the continual-learning design space.

# 05. OFT: Efficient Fine-Tuning of Transformers via Orthogonal Finetuning

## Paper Information

**Title:** OFT: Efficient Fine-Tuning of Transformers via Orthogonal Finetuning  
**Authors:** Hanqing Wang et al.  
**Year:** 2023  
**Venue:** NeurIPS 2023  
**DOI / Link:** https://arxiv.org/abs/2306.07280  

## Core Idea

OFT constrains updates through orthogonal transformations so the pretrained structure is preserved better during adaptation.

## Main Contribution

- Proposes a PEFT method that reduces representational disruption.
- Frames efficient adaptation as structure-preserving transformation.
- Expands the edge-usable PEFT toolkit beyond LoRA-only choices.

## Method

- Parameterize fine-tuning through orthogonal transformations.
- Keep the pretrained weight geometry more stable.
- Evaluate against other PEFT baselines on downstream tasks.

## Experimental Evidence

**Datasets:** Multiple standard NLP and vision-language benchmarks.  
**Models:** Transformer backbones.  
**Hardware:** Not specified here.  
**Metrics:** Downstream task performance under PEFT constraints.  
**Results:** OFT reports competitive or improved performance while preserving parameter efficiency.  

## Limitations

- Operational tooling is less mature than LoRA tooling.
- Continual-learning and replay behavior are not central in the paper.
- Edge deployment evidence is indirect.

## Engineering Takeaways

- Consider structure-preserving PEFT when sequential updates damage prior behavior.
- New PEFT methods should be judged by replay stability, not only headline accuracy.
- Simpler tooling may still outweigh theoretical gains in production.

## Relevance

**Edge AI:** 3/5  
**Continual Learning:** 3/5  
**Memory Management:** 2/5  
**Context Poisoning / Security:** 1/5  
**Production Readiness:** 3/5  

OFT is relevant as a possible lower-interference update path. It is more experimental than LoRA or QLoRA for near-term deployment.

# 06. Direct Preference Optimization: Your Language Model is Secretly a Reward Model

## Paper Information

**Title:** Direct Preference Optimization: Your Language Model is Secretly a Reward Model  
**Authors:** Rafael Rafailov et al.  
**Year:** 2023  
**Venue:** NeurIPS 2023  
**DOI / Link:** https://arxiv.org/abs/2305.18290  

## Core Idea

DPO simplifies alignment by optimizing directly on preference pairs instead of training a separate reward model and running RLHF.

## Main Contribution

- Provides a simpler alternative to RLHF.
- Makes preference alignment easier to reproduce and validate.
- Fits well with offline adapter refresh workflows.

## Method

- Use preferred and dispreferred response pairs.
- Optimize a closed-form objective derived from reward-model equivalence.
- Avoid a separate reinforcement-learning loop.

## Experimental Evidence

**Datasets:** Preference datasets for summarization and dialogue.  
**Models:** LLM instruction-tuning backbones.  
**Hardware:** Not specified here.  
**Metrics:** Preference win rates and downstream quality.  
**Results:** DPO matches or exceeds RLHF-style baselines with a simpler training recipe.  

## Limitations

- Preference data collection remains a bottleneck.
- The method does not directly address catastrophic forgetting.
- Edge-side online use is not the target scenario.

## Engineering Takeaways

- Prefer DPO to heavyweight RLHF if the team wants an auditable offline alignment stage.
- Treat preference optimization as a release-time step after replay validation.
- Keep preference datasets versioned alongside adapters.

## Relevance

**Edge AI:** 4/5  
**Continual Learning:** 4/5  
**Memory Management:** 1/5  
**Context Poisoning / Security:** 2/5  
**Production Readiness:** 5/5  

DPO matters because edge agents still need behavior updates, not only knowledge updates. It offers a tractable path for alignment changes in a bounded update loop.

# 07. Model Soups: Averaging Weights of Multiple Fine-Tuned Models Improves Accuracy without Increasing Inference Time

## Paper Information

**Title:** Model Soups: Averaging Weights of Multiple Fine-Tuned Models Improves Accuracy without Increasing Inference Time  
**Authors:** Mitchell Wortsman et al.  
**Year:** 2022  
**Venue:** ICML 2022  
**DOI / Link:** https://arxiv.org/abs/2203.05482  

## Core Idea

Model soups show that separately fine-tuned models can sometimes be averaged into a better single model without inference overhead.

## Main Contribution

- Demonstrates the practical value of weight averaging across fine-tuned checkpoints.
- Opens a path to combine specialized improvements without ensembles.
- Connects directly to checkpoint-merging workflows.

## Method

- Fine-tune multiple model variants.
- Average weights in parameter space under compatibility assumptions.
- Compare to best single model and ensembling baselines.

## Experimental Evidence

**Datasets:** Vision and multimodal benchmarks.  
**Models:** Large pretrained backbones.  
**Hardware:** Not specified here.  
**Metrics:** Task accuracy and robustness.  
**Results:** Weight averaging often improves final quality with no extra inference cost.  

## Limitations

- Model compatibility is crucial.
- The paper is not centered on language-agent safety or replay.
- Sequential continual updates can still interfere before merge time.

## Engineering Takeaways

- Keep branch-specific adapters or checkpoints available for later merge experiments.
- Merging is attractive when multiple narrow capabilities are trained independently.
- Always validate merged artifacts against a replay suite.

## Relevance

**Edge AI:** 3/5  
**Continual Learning:** 4/5  
**Memory Management:** 1/5  
**Context Poisoning / Security:** 1/5  
**Production Readiness:** 4/5  

Model soups are useful for release engineering more than live learning. They matter because they can reduce destructive sequential overwrites.

# 08. TIES-Merging: Resolving Interference When Merging Models

## Paper Information

**Title:** TIES-Merging: Resolving Interference When Merging Models  
**Authors:** Prateek Yadav et al.  
**Year:** 2023  
**Venue:** NeurIPS 2023  
**DOI / Link:** https://arxiv.org/abs/2306.01708  

## Core Idea

TIES-Merging improves model merging by explicitly trimming, electing, and sign-resolving conflicting updates.

## Main Contribution

- Addresses interference in naive checkpoint merging.
- Provides a practical merging procedure for multi-task or multi-branch training.
- Makes checkpoint merging more realistic for continual capability integration.

## Method

- Trim small updates.
- Elect salient parameters.
- Resolve sign conflicts before merging checkpoints.

## Experimental Evidence

**Datasets:** Instruction tuning and multi-task benchmarks.  
**Models:** LLM and VLM fine-tuned checkpoints.  
**Hardware:** Not specified here.  
**Metrics:** Task performance after merge.  
**Results:** TIES-Merging outperforms simple averaging and reduces merge-time degradation.  

## Limitations

- Merge quality still depends on source checkpoint diversity.
- Safety regressions are not the primary focus.
- Tool-use and memory behavior need separate validation.

## Engineering Takeaways

- Do not average adapters or checkpoints blindly.
- Conflict-aware merging is important when combining specialized updates.
- Merge evaluation should include edge latency and regression tests, not only task metrics.

## Relevance

**Edge AI:** 3/5  
**Continual Learning:** 4/5  
**Memory Management:** 1/5  
**Context Poisoning / Security:** 1/5  
**Production Readiness:** 4/5  

TIES-Merging is one of the clearest papers for operational checkpoint composition. It is relevant when continual updates are trained on separate branches and later consolidated.

# 09. Learning to Route for Dynamic Adapter Composition in Continual Learning with Language Models

## Paper Information

**Title:** Learning to Route for Dynamic Adapter Composition in Continual Learning with Language Models  
**Authors:** Vladimir Araujo, Marie-Francine Moens, Tinne Tuytelaars  
**Year:** 2024  
**Venue:** arXiv preprint  
**DOI / Link:** https://arxiv.org/abs/2408.09053  

## Core Idea

The paper learns how to compose previously trained adapters with routing networks instead of relying on fixed selection heuristics.

## Main Contribution

- Connects continual learning and adapter composition directly.
- Uses isolated module training plus learned routing for better reuse.
- Reduces interference between old and new PEFT modules.

## Method

- Train a new PEFT module per task.
- Keep a small memory from previous tasks.
- Learn routers that compose modules dynamically at inference time.

## Experimental Evidence

**Datasets:** Continual-learning benchmarks for language models.  
**Models:** PEFT-enabled language backbones.  
**Hardware:** Not specified here.  
**Metrics:** Continual-learning accuracy and generalization.  
**Results:** The method improves adapter composition quality relative to simpler routing strategies.  

## Limitations

- It is still a preprint.
- Router complexity may be heavy for small edge stacks.
- Real-time edge latency is not the main evaluation target.

## Engineering Takeaways

- Store adapters as reusable modules, not disposable updates.
- Routing can be a better control surface than weight overwriting.
- Small memory buffers remain useful even in PEFT-centric CL systems.

## Relevance

**Edge AI:** 3/5  
**Continual Learning:** 5/5  
**Memory Management:** 2/5  
**Context Poisoning / Security:** 1/5  
**Production Readiness:** 3/5  

This is one of the most directly on-topic modern CL papers in the adapter era. It is promising for future work, even if it is not the easiest first production step.

# 10. Choice of PEFT Technique in Continual Learning: Prompt Tuning is Not All You Need

## Paper Information

**Title:** Choice of PEFT Technique in Continual Learning: Prompt Tuning is Not All You Need  
**Authors:** Martin Wistuba et al.  
**Year:** 2024  
**Venue:** arXiv preprint  
**DOI / Link:** https://arxiv.org/abs/2406.03216  

## Core Idea

The paper shows that prior continual-learning results depended too heavily on prompt tuning, and that LoRA-style choices can work better.

## Main Contribution

- Challenges an unexamined design assumption in recent CL work.
- Replaces prompt tuning with alternative PEFT choices in CL pipelines.
- Reports better accuracy with competitive speed.

## Method

- Swap prompt tuning for LoRA in established CL methods.
- Evaluate across domain-incremental and class-incremental settings.
- Compare quality and efficiency trade-offs.

## Experimental Evidence

**Datasets:** Multiple continual-learning benchmarks.  
**Models:** Transformer language models using PEFT.  
**Hardware:** Not specified here.  
**Metrics:** Continual-learning accuracy and speed.  
**Results:** LoRA-based variants outperform prompt-tuning variants across several benchmark settings.  

## Limitations

- Still a preprint.
- Benchmarks are not edge-agent benchmarks.
- Does not solve long-horizon personalization safety.

## Engineering Takeaways

- Do not inherit PEFT choices from older CL papers without ablation.
- For edge LLMs, LoRA may be a safer first PEFT choice than prompt tuning.
- Evaluate update methods by end-to-end system behavior, not only benchmark tradition.

## Relevance

**Edge AI:** 4/5  
**Continual Learning:** 5/5  
**Memory Management:** 2/5  
**Context Poisoning / Security:** 1/5  
**Production Readiness:** 3/5  

This paper is useful because it turns a vague CL design decision into an explicit engineering ablation. That is exactly the kind of judgment needed for a Version 2 architecture.

# 11. Continual Learning for Large Language Models: A Survey

## Paper Information

**Title:** Continual Learning for Large Language Models: A Survey  
**Authors:** Tongtong Wu et al.  
**Year:** 2024  
**Venue:** arXiv survey  
**DOI / Link:** https://arxiv.org/abs/2402.01364  

## Core Idea

The survey organizes continual learning for LLMs across pretraining, instruction tuning, and alignment, and compares CL to retrieval and model editing.

## Main Contribution

- Provides a structured map of the LLM continual-learning landscape.
- Highlights evaluation gaps and open challenges.
- Clarifies when retrieval or editing may be preferable to continual training.

## Method

- Survey recent LLM continual-learning work.
- Group methods by stage of adaptation and update goal.
- Review benchmarks, failure modes, and open research questions.

## Experimental Evidence

**Datasets:** Survey paper.  
**Models:** Survey paper.  
**Hardware:** Not applicable.  
**Metrics:** Literature coverage and taxonomy.  
**Results:** The survey concludes that continual learning for LLMs remains constrained by forgetting, cost, and evaluation difficulty.  

## Limitations

- It does not add new experimental results.
- It is a survey rather than a deployment study.
- Edge-specific constraints are still underrepresented.

## Engineering Takeaways

- Use retrieval and editing when a full learning loop is unnecessary.
- Separate continual pretraining, instruction tuning, and alignment in the system design.
- Treat evaluation as a first-class problem before expanding update autonomy.

## Relevance

**Edge AI:** 4/5  
**Continual Learning:** 5/5  
**Memory Management:** 2/5  
**Context Poisoning / Security:** 1/5  
**Production Readiness:** 3/5  

This survey is useful as a Version 2 map of the space. It helps anchor design choices instead of treating all model updates as a single category.

# 12. AdapterFusion: Non-Destructive Task Composition for Transfer Learning

## Paper Information

**Title:** AdapterFusion: Non-Destructive Task Composition for Transfer Learning  
**Authors:** Jonas Pfeiffer et al.  
**Year:** 2021  
**Venue:** EACL 2021  
**DOI / Link:** https://aclanthology.org/2021.eacl-main.39/  

## Core Idea

AdapterFusion composes knowledge from multiple task adapters without destructive sequential fine-tuning.

## Main Contribution

- Shows that separate adapters can be combined productively.
- Reduces the need to overwrite a single model repeatedly.
- Anticipates modern adapter-composition and merge workflows.

## Method

- Train task-specific adapters separately.
- Learn a fusion mechanism over the frozen adapter set.
- Compare to sequential transfer baselines.

## Experimental Evidence

**Datasets:** Multiple NLP transfer benchmarks.  
**Models:** BERT-family models with adapters.  
**Hardware:** Not specified here.  
**Metrics:** Transfer performance across tasks.  
**Results:** AdapterFusion improves multi-task transfer while preserving prior task modules.  

## Limitations

- Older model family and pre-LLM scale assumptions.
- Additional fusion logic adds runtime complexity.
- Not evaluated on edge-agent pipelines.

## Engineering Takeaways

- Modular adapters are safer than repeated overwrite.
- Composition is a legitimate alternative to continual re-training.
- Preserve adapters as reusable assets in the release process.

## Relevance

**Edge AI:** 3/5  
**Continual Learning:** 4/5  
**Memory Management:** 1/5  
**Context Poisoning / Security:** 1/5  
**Production Readiness:** 4/5  

This is a foundational composition paper that still maps well to modern adapter stacks. It supports non-destructive capability growth.

# 13. Learning without Forgetting

## Paper Information

**Title:** Learning without Forgetting  
**Authors:** Zhizhong Li, Derek Hoiem  
**Year:** 2016  
**Venue:** ECCV 2016  
**DOI / Link:** https://arxiv.org/abs/1606.09282  

## Core Idea

Learning without Forgetting preserves prior task behavior during new-task adaptation by distilling old outputs while training on new data.

## Main Contribution

- Establishes a simple non-replay forgetting mitigation strategy.
- Frames continual learning as simultaneous preservation and adaptation.
- Remains a foundational reference for sequential update safety.

## Method

- Keep the old model outputs as soft targets.
- Train on new-task data while matching old predictions.
- Avoid requiring original old-task training data.

## Experimental Evidence

**Datasets:** Vision benchmarks.  
**Models:** CNN backbones.  
**Hardware:** Not specified here.  
**Metrics:** New-task and old-task accuracy retention.  
**Results:** The method preserves more prior performance than naive fine-tuning.  

## Limitations

- Originates outside modern LLM settings.
- Distillation quality may degrade over long update chains.
- Does not address edge deployment constraints directly.

## Engineering Takeaways

- Preserve prior behavior explicitly during each approved update.
- Distillation-style retention checks are still useful in LLM release pipelines.
- Replay is not the only retention mechanism.

## Relevance

**Edge AI:** 2/5  
**Continual Learning:** 5/5  
**Memory Management:** 1/5  
**Context Poisoning / Security:** 1/5  
**Production Readiness:** 3/5  

This is a foundational forgetting-control paper. It remains relevant as a conceptual template for preserving prior behavior across adapter releases.

# 14. Overcoming Catastrophic Forgetting in Neural Networks

## Paper Information

**Title:** Overcoming Catastrophic Forgetting in Neural Networks  
**Authors:** James Kirkpatrick et al.  
**Year:** 2017  
**Venue:** PNAS 2017  
**DOI / Link:** https://www.pnas.org/doi/10.1073/pnas.1611835114  

## Core Idea

Elastic Weight Consolidation protects important parameters from changing too much when learning new tasks.

## Main Contribution

- Introduces a widely used continual-learning regularization method.
- Quantifies parameter importance using Fisher information.
- Makes forgetting control explicit and interpretable.

## Method

- Estimate parameter importance after a task.
- Penalize changes to important parameters during new-task learning.
- Measure retention versus adaptation trade-offs.

## Experimental Evidence

**Datasets:** Sequential learning benchmarks.  
**Models:** Neural network backbones.  
**Hardware:** Not specified here.  
**Metrics:** Forgetting and transfer quality.  
**Results:** EWC retains more old-task performance than naive fine-tuning across sequential tasks.  

## Limitations

- Parameter-importance estimation can be approximate.
- Scaling to modern LLMs is not straightforward.
- Does not resolve deployment complexity on edge hardware.

## Engineering Takeaways

- Protecting critical weights remains an important design intuition.
- In LLM systems, the safer equivalent may be to update fewer weights rather than regularize all of them.
- Use EWC more as guidance than as the first implementation choice.

## Relevance

**Edge AI:** 2/5  
**Continual Learning:** 5/5  
**Memory Management:** 1/5  
**Context Poisoning / Security:** 1/5  
**Production Readiness:** 2/5  

EWC is foundational for understanding forgetting. It is less likely to be the deployed solution for Phi-4-mini, but it explains why bounded PEFT is attractive.

# 15. Continual Learning Through Synaptic Intelligence

## Paper Information

**Title:** Continual Learning Through Synaptic Intelligence  
**Authors:** Friedemann Zenke, Ben Poole, Surya Ganguli  
**Year:** 2017  
**Venue:** ICML 2017  
**DOI / Link:** https://proceedings.mlr.press/v70/zenke17a.html  

## Core Idea

Synaptic Intelligence tracks parameter importance during learning and penalizes future changes that would damage earlier knowledge.

## Main Contribution

- Provides an online alternative to post-hoc importance estimation.
- Strengthens the family of regularization-based forgetting mitigations.
- Remains influential in continual-learning system design.

## Method

- Accumulate path-integrated importance during training.
- Use that importance to regularize future updates.
- Compare retention against other continual-learning baselines.

## Experimental Evidence

**Datasets:** Continual-learning benchmarks.  
**Models:** Neural network backbones.  
**Hardware:** Not specified here.  
**Metrics:** Retention and transfer quality.  
**Results:** Synaptic Intelligence mitigates forgetting and competes well with other regularization approaches.  

## Limitations

- It predates current LLM and edge-agent practice.
- Does not address retrieval or adapter composition.
- Direct production use on Jetson-class stacks is unlikely.

## Engineering Takeaways

- Online importance tracking is conceptually valuable for future PEFT schedulers.
- The core lesson is still to minimize destructive updates.
- Use SI as a conceptual bridge, not as the default production mechanism.

## Relevance

**Edge AI:** 2/5  
**Continual Learning:** 5/5  
**Memory Management:** 1/5  
**Context Poisoning / Security:** 1/5  
**Production Readiness:** 2/5  

This paper belongs in the foundational set because it clarifies how to reason about weight stability across sequential updates. That remains important even in modern adapter-based systems.
