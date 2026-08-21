# Architecture

## Design objective

LocaLens separates factual computation from generative reasoning.

The system is designed so that domain services compute or retrieve facts, while the language model interprets user intent and communicates validated evidence.

## Core flow

```text
User
 |
 v
Gate A / Context Resolution
 |
 v
Capability Selection
 |
 v
Profile Evidence Planning
 |
 v
Domain Tools / Services
 |
 v
Evidence Package
 |
 v
Context Validation
 |
 v
LLM Generation
 |
 v
Gate B / Release Decision
 |
 +--> ACCEPT
 +--> RETRY
 +--> ABSTAIN
```

## Deterministic vs semantic authority

A key architectural distinction is:

- **LLMs** are used for semantic interpretation and semantic judgment.
- **Python / deterministic code** enforces formal invariants, evidence states, tool constraints, retry limits, and release boundaries where those properties are mechanically verifiable.

LocaLens intentionally avoids pretending that deterministic code can fully judge open-ended semantic correctness.

## Domain boundaries

Specialized domains include:

- mobility
- school mobility
- education
- safety
- amenities
- cycling
- parking
- neighborhood
- work commute

MCP is used as an explicit capability/tool boundary, while domain services perform the underlying deterministic work.

## Evidence model

Evidence metadata can carry:

- state
- sources
- source version
- source update timestamp
- observation timestamp
- warnings / limitations

Evidence states include:

```text
KNOWN
PARTIAL
UNAVAILABLE
NOT_APPLICABLE
```

## Context engineering

Rather than sending every available fact to the LLM, LocaLens selects the evidence required for the current interpretation.

This reduces irrelevant context and makes the factual boundary explicit.

## Failure behavior

The system can:

- accept
- retry
- clarify
- abstain

A missing or unsupported fact should not become a fabricated answer.
