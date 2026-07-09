## Paper Information

**Title:** Reasoning with Language Model is Planning with World Model  
**Authors:** Shibo Hao, Yi Gu, Haodi Ma, Joshua Jiahua Hong, Zhen Wang, Daisy Zhe Wang, Zhiting Hu  
**Year:** 2023  
**Venue:** EMNLP 2023  
**DOI / Link:** https://arxiv.org/abs/2305.14992  

## Core Idea

RAP reframes LLM reasoning as planning with a world model and reward-guided search. It replaces one-pass reasoning with a deliberate search process over candidate trajectories.

## Main Contribution

- Introduces the RAP framework that uses an LLM as both agent and world model.
- Combines state prediction, reward design, and MCTS-style planning.
- Shows large gains on planning and reasoning tasks over strong prompting baselines.

## Method

- Defines states and actions for each reasoning domain.
- Uses the LLM to predict future states under actions.
- Applies Monte Carlo Tree Search with reward signals to explore reasoning paths.

## Experimental Evidence

**Datasets:** Blocksworld, GSM8K, and PrOntoQA.  
**Models:** LLaMA-33B and other LLM baselines.  
**Hardware:** Not specified in the accessible source excerpt.  
**Metrics:** Success rate and task performance on plan generation, math reasoning, and logical inference.  
**Results:** The paper reports that RAP on LLaMA-33B surpasses GPT-4 with Chain-of-Thought by 33% relative improvement in one plan-generation setting.  

## Limitations

- The method increases inference-time complexity.
- It is oriented to reasoning quality rather than low-power deployment.
- The accessible excerpt does not provide the full cost table.

## Engineering Takeaways

- Evaluation-time search can be more practical than always retraining.
- State tracking and reward functions are useful scaffolding for agent regression loops.
- For Jetson deployments, selective replay and evaluator checks may give better ROI than continual online updates.

## Relevance

**Edge AI:** 3/5  
**Continual Learning:** 4/5  
**Memory Management:** 3/5  
**Context Poisoning / Security:** 1/5  
**Production Readiness:** 3/5  

This paper is valuable for verifiable learning loops and agent evaluation design. It is less about edge hardware directly and more about how to structure improvement safely.
