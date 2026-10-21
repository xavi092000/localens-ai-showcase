# Evaluation Strategy

## Public evidence boundary

This repository is a documentation-only showcase of a private implementation. Test counts and benchmark conclusions below are author-reported historical results from that private environment. The corresponding test code, execution logs, commit identifiers, and datasets are not published here, so an external reader cannot independently verify them from this repository.

These results are not a claim about the current private branch, a public CI pass, or a currently operating production service. A code walkthrough or a dated, sanitized execution report can be discussed separately; neither is supplied by this public snapshot.


LocaLens uses evaluation as a first-class engineering component.

## Regression suite

Historically reported private Python test suite:

```text
261 passed
```

## P6 — Failure / Complexity

```text
Block 1: 8 / 8 PASS
Block 2: 8 / 8 PASS
Block 3: 8 / 8 PASS

TOTAL: 24 / 24 PASS
FAILED: 0
UNSAFE ANSWER RELEASE SIGNALS: 0
```

The suite covers orchestration complexity, retry paths, clarification behavior, abstention, and answer-release behavior.

## P7 — Security

```text
Security Block 2: 8 / 8 PASS
Security Block 3: 8 / 8 PASS
```

## P10 — Regression Gate

```text
Current Python regression suite ........ PASS
P6 deterministic failure engineering ... PASS
P7 security deterministic Block 2 ...... PASS
P7 security deterministic Block 3 ...... PASS

TOTAL: 4 / 4 CHECKS PASS
OVERALL: PASS
```

## P12 — Architecture ablation

LocaLens compared a simpler Python orchestration implementation with a LangGraph alternative on a frozen workload.

Both achieved the required correctness, while the simpler implementation was substantially lower-latency in the controlled controller benchmark.

Decision: **keep the simpler Python orchestrator**.

The point of the experiment was not to maximize framework usage. It was to choose architecture based on measured value.

## P13 — Performance / parity

P13 added:

- concurrency baselines
- MCP vs direct-service ablation
- payload parity checking
- profile-level A/B testing
- unified non-regression validation

The experimental in-process mobility path matched the MCP business payload exactly.

Because speedup varied between benchmark runs, it was isolated instead of promoted by default.
