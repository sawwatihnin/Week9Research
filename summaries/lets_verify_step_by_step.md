## Paper Information
Title: Let's Verify Step by Step
Authors: Hunter Lightman, Vineet Kosaraju, Yura Burda, Harri Edwards, Bowen Baker, Teddy Lee, Jan Leike, John Schulman, Ilya Sutskever, Karl Cobbe
Year: 2023
Venue: Reported as ICLR 2024 in secondary indexing; primary proceedings link not independently verified during collection
DOI / Link: https://arxiv.org/abs/2305.20050

## Core Idea
The paper argues that supervising intermediate reasoning steps can improve reliability more than only supervising final answers. It is relevant to verifiable continual learning because it elevates verifier signals into the training loop.

## Main Contribution
- Popularizes process supervision for reasoning models.
- Shows verifier-style signals can outperform pure outcome-only training.
- Provides a concrete pattern for integrating checks into learning.

## Method
- Trains or evaluates models with step-level supervision.
- Compares process-based and outcome-based supervision signals.
- Uses reasoning tasks where intermediate correctness is observable.

## Experimental Evidence
Datasets: Math/reasoning tasks.
Models: Language models trained or evaluated with process supervision.
Hardware: Not specified in accessible metadata.
Metrics: Reasoning accuracy and supervision-quality comparisons.
Results: Reports stronger performance from process-supervised approaches in the studied setting.

## Limitations
- Not an edge-agent paper directly.
- Venue verification was not completed from a primary proceedings page during collection.
- Focus is reasoning supervision rather than full continual deployment loops.

## Engineering Takeaways
- Verifier signals are more useful when attached to intermediate states.
- Logging intermediate steps can enable safer continual improvement.
- Validation loops should score trajectories, not only final outputs.

## Relevance
Edge AI: 3/5
Continual Learning: 4/5
Memory Management: 1/5
Context Poisoning / Security: 2/5
Production Readiness: 3/5
