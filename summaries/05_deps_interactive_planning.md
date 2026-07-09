## Paper Information

**Title:** Describe, Explain, Plan and Select: Interactive Planning with Large Language Models Enables Open-World Multi-Task Agents  
**Authors:** Zihao Wang, Shaofei Cai, Guanzhou Chen, Anji Liu, Xiaojian Ma, Yitao Liang  
**Year:** 2023  
**Venue:** NeurIPS 2023  
**DOI / Link:** https://arxiv.org/abs/2302.01560  

## Core Idea

DEPS improves open-world agent planning by combining plan generation with execution descriptions, self-explanations, and goal selection. Instead of only generating a plan, it iteratively refines behavior using structured feedback.

## Main Contribution

- Proposes an interactive planning loop for LLM-driven agents.
- Adds a goal selector to rank parallel candidate subgoals.
- Demonstrates strong multi-task gains in open-world environments.

## Method

- Generates an initial plan with an LLM.
- Uses descriptions of execution and self-explanations of failures for correction.
- Trains a selector module to rank subgoals by estimated completion steps.

## Experimental Evidence

**Datasets:** Minecraft tasks, ALFWorld, and tabletop manipulation settings.  
**Models:** Large language model planners with a goal selector.  
**Hardware:** Not specified in the accessible source excerpt.  
**Metrics:** Task completion performance across multi-task open-world settings.  
**Results:** The paper reports robust completion of 70+ Minecraft tasks and nearly doubled overall performance.  

## Limitations

- The setting is open-world planning, not edge-device deployment.
- The paper does not target Phi-4-mini-scale serving directly.
- The accessible source excerpt does not include the hardware table.

## Engineering Takeaways

- Planning quality improves when failure explanations are stored and reused.
- Subgoal ranking is a useful memory function distinct from raw context storage.
- A compact edge agent can benefit from a planner memory loop even without full continual fine-tuning.

## Relevance

**Edge AI:** 3/5  
**Continual Learning:** 4/5  
**Memory Management:** 4/5  
**Context Poisoning / Security:** 1/5  
**Production Readiness:** 3/5  

This paper is useful for agent-side memory and learning-loop design. It is more relevant to orchestration than to low-level model training.
