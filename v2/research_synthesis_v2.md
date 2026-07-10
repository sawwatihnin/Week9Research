# Research Synthesis Version 2

This report synthesizes the new literature added under `Week9Research/v2`. It is intentionally additive: the goal is to deepen Version 1 rather than restate it.

## Section 1 - What changed from Version 1

Version 1 established the basic architecture direction: retrieval-first adaptation, bounded PEFT updates, explicit memory management, and context-isolation defenses. The new literature strengthens that direction in three ways:

- It makes PEFT and model-merging look more operational than full fine-tuning for constrained systems.
- It treats memory as a policy layer, not only a storage layer.
- It makes evaluation and replay infrastructure look like mandatory product surface area rather than optional tooling.

## Section 2 - Continual learning update

The strongest practical pattern is that continual improvement should be mostly data-side and memory-side, with weight updates occurring on a schedule instead of continuously on device.

Recurring evidence:

- LoRA-class methods remain the practical baseline.
- QLoRA and related low-footprint updates make offline refreshes more realistic for small edge deployments.
- Model merging gives a lower-risk path for combining task-specific improvements than repeatedly overwriting a single adapter.
- Classic forgetting defenses such as EWC, Synaptic Intelligence, and Learning without Forgetting still matter conceptually, but modern edge deployments benefit more from reducing update frequency than from relying on those methods alone.

## Section 3 - Memory management update

The new memory papers make a stronger distinction between:

- runtime memory for inference efficiency
- agent memory for durable behavior improvement
- retrieval memory for external knowledge grounding
- self-feedback memory for iterative correction

The practical implication is that one "memory system" is not enough. Phi-4-mini on Jetson should instead use several narrow memory paths with different write rules and eviction budgets.

## Section 4 - Security update

The new security set confirms that prompt injection is only one part of a wider trusted-context problem.

The attack surface now clearly includes:

- retrieved text
- vector or graph stores
- retriever tuning data
- tool outputs
- long conversation carry-over
- automated evaluators that can be manipulated by the same context they score

The new literature also shifts the defense story away from clever prompts and toward isolation, validation, provenance, and replayable testing.

## Section 5 - Evaluation systems update

The biggest Version 2 change is the importance of evaluation infrastructure. The literature and technical systems both converge on the same idea:

- store traces
- label outcomes
- replay failures
- compare runs deterministically where possible
- use observability to decide whether model, prompt, memory, or tool changes actually helped

Without that layer, continual learning and agent memory both become unsafe to ship.

## Section 6 - Recommended Version 2 architecture for Phi-4-mini on Jetson Orin Nano

Recommended stack:

1. Use Phi-4-mini as a mostly frozen base model.
2. Put task knowledge updates into retrieval and semantic memory first.
3. Keep a compact episodic store in SQLite for failures, user corrections, and successful traces.
4. Use PEFT adapters for approved offline refreshes only.
5. Evaluate every adapter or prompt change against a replay suite built from real traces.
6. Enforce structured tool interfaces and prompt/data separation at every boundary.
7. Track latency, memory footprint, cache pressure, and regression scores together.

## Section 7 - Open problems

- Quantization-aware continual learning is still under-evidenced in real edge-agent workflows.
- Memory pruning policies are less mature than retrieval and storage mechanisms.
- Long-context security defenses still lag behind the rate of new attack techniques.
- Cross-run evaluation still struggles with non-determinism in agentic systems.

## Section 8 - Bottom line

Version 2 supports a disciplined architecture:

- frozen or mostly frozen base model
- retrieval-first adaptation
- narrow, typed memory subsystems
- offline PEFT refreshes
- aggressive replay and observability
- zero trust for unstructured external context
