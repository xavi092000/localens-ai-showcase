# Performance Engineering

## Why performance was tested

The stable system was already functionally correct. Performance work was therefore treated as an experiment, not as permission to rewrite a working runtime.

## P13 load baseline

Concurrent mobility calls were tested at:

```text
1
5
10
20
```

The system remained successful at all tested concurrency levels, but latency increased under heavier load.

## MCP vs direct-service ablation

A controlled comparison isolated the MCP subprocess boundary from the underlying deterministic mobility service.

At concurrency 20 in one benchmark:

```text
MCP P95       ~66.45 s
Direct P95    ~17.93 s
```

Both paths completed without request failures in that run.

## Parity validation

Before any runtime promotion, the experimental in-process candidate was compared to the MCP path.

```text
BUSINESS PAYLOAD EXACT MATCH: True
MCP EVIDENCE CONTRACT PRESENT: True
PARITY RESULT: PASS
```

## Profile A/B

Profile-level A/B runs showed variable speedups across executions.

Examples observed during the experiment included:

```text
~2.72x
~1.20x
~1.00x
```

Because the improvement was not consistently repeatable, the optimization was **not promoted into the stable runtime**.

## Engineering decision

The performance work was retained as an isolated experiment.

This demonstrates a deliberate rule:

> A production change requires both behavioral safety and repeatable operational value.
