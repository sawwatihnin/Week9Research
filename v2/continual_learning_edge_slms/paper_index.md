# Continual Learning for Edge SLMs - Paper Index

## Scope

This set expands the continual-learning portion of Version 1 with additional literature on PEFT, forgetting control, model merging, and preference-alignment workflows that are relevant to edge deployment.

## Paper Set

| # | Paper | Year | Venue / Type | Category |
|---|---|---:|---|---|
| 1 | LoRA: Low-Rank Adaptation of Large Language Models | 2022 | ICLR | 2022+ |
| 2 | Few-Shot Parameter-Efficient Fine-Tuning is Better and Cheaper than In-Context Learning | 2022 | NeurIPS | 2022+ |
| 3 | QLoRA: Efficient Finetuning of Quantized LLMs | 2023 | NeurIPS | 2022+ |
| 4 | AdaLoRA: Adaptive Budget Allocation for Parameter-Efficient Fine-Tuning | 2023 | ICLR | 2022+ |
| 5 | OFT: Efficient Fine-Tuning of Transformers via Orthogonal Finetuning | 2023 | NeurIPS | 2022+ |
| 6 | Direct Preference Optimization: Your Language Model is Secretly a Reward Model | 2023 | NeurIPS | 2022+ |
| 7 | Model Soups: Averaging Weights of Multiple Fine-Tuned Models Improves Accuracy without Increasing Inference Time | 2022 | ICML | 2022+ |
| 8 | TIES-Merging: Resolving Interference When Merging Models | 2023 | NeurIPS | 2022+ |
| 9 | Learning to Route for Dynamic Adapter Composition in Continual Learning with Language Models | 2024 | arXiv preprint | 2022+ |
| 10 | Choice of PEFT Technique in Continual Learning: Prompt Tuning is Not All You Need | 2024 | arXiv preprint | 2022+ |
| 11 | Continual Learning for Large Language Models: A Survey | 2024 | arXiv survey | 2022+ |
| 12 | AdapterFusion: Non-Destructive Task Composition for Transfer Learning | 2021 | EACL | Foundational |
| 13 | Learning without Forgetting | 2016 | ECCV | Foundational |
| 14 | Overcoming Catastrophic Forgetting in Neural Networks | 2017 | PNAS | Foundational |
| 15 | Continual Learning Through Synaptic Intelligence | 2017 | ICML | Foundational |

## Why these papers

This set fills the gap between classic forgetting control and modern PEFT-heavy update pipelines. For Phi-4-mini on Jetson, the main engineering lesson is to treat continual learning as scheduled adapter evolution plus replay validation, not as free-form online retraining.
