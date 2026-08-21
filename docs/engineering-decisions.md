# Engineering Decisions

## 1. Evidence over model confidence

The LLM is not treated as a trusted factual database.

Validated evidence defines the factual boundary.

## 2. Semantic judgment stays semantic

LocaLens experimented with deterministic validation of model decisions, but not every semantic decision can be reliably reduced to Python rules.

The architecture therefore uses:

- LLMs for semantic interpretation/judgment;
- deterministic code for mechanically verifiable invariants.

## 3. Abstention is a feature

If evidence cannot support a reliable answer, the system can abstain instead of fabricating one.

## 4. Simpler architecture wins when correctness is equal

A controlled LangGraph ablation did not justify replacing the simpler Python orchestrator.

Decision: retain the simpler implementation.

## 5. Performance changes require proof

P13 identified measurable MCP/runtime overhead and validated an alternative path.

Because the speedup was inconsistent across repeated profile-level runs, the stable runtime was not replaced.

## 6. Stable and experimental work stay isolated

The project uses separate Git branches for stable runtime and performance experimentation.

This allows investigation without placing the validated pipeline at unnecessary risk.
