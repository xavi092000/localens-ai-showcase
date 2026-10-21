# LocaLens AI

## Public evidence boundary

This repository is a documentation-only showcase of a private implementation. Test counts and benchmark conclusions below are author-reported historical results from that private environment. The corresponding test code, execution logs, commit identifiers, and datasets are not published here, so an external reader cannot independently verify them from this repository.

These results are not a claim about the current private branch, a public CI pass, or a currently operating production service. A code walkthrough or a dated, sanitized execution report can be discussed separately; neither is supplied by this public snapshot.


> Evidence-grounded AI decision-support for residential location intelligence in Montréal.

LocaLens is a production-oriented AI engineering project that combines deterministic local-data services, geospatial routing, Model Context Protocol (MCP) tools, agentic orchestration, evidence-aware generation, reliability gates, security evaluations, observability, and regression testing.

**The implementation source code is private.**  
This public repository is a technical showcase: architecture, engineering decisions, validation methodology, and selected results only.

---

## Why this project exists

Residential decisions are multi-factor and evidence-sensitive. A useful system must reason across transportation, schools, safety, amenities, cycling, parking, and neighborhood context without turning missing evidence into confident claims.

LocaLens is designed around one rule:

> **The LLM is not the factual authority. Validated evidence is.**

---

## What LocaLens evaluates

- Public-transit and metro access
- Work commute context
- Assigned schools and education context
- Safety indicators
- Amenities and daily-life services
- Cycling infrastructure
- Parking context
- Neighborhood characteristics
- Address-to-address comparisons

---

## High-level architecture

```text
User Question
      |
      v
Intent / Context Resolution
      |
      v
Agentic Orchestration
      |
      +-------------------------------+
      |               |               |
      v               v               v
 Mobility         Education        Safety
      |               |               |
      +-------+-------+-------+-------+
              |
              v
       Specialized MCP Tools
              |
              v
   Deterministic Data Services
              |
              v
     Evidence / Provenance Layer
              |
              v
        Validated Context
              |
              v
              LLM
              |
              v
       Validation / Gates
              |
        +-----+-----+
        |           |
      ACCEPT      ABSTAIN
        |
        v
   User Response
```

See [Architecture](docs/architecture.md) for more detail.

---

## Example decision flow

A prospective renter comparing two Montréal residences can ask:

> **Which location better fits my daily life, considering transit access, commute, schools, safety, cycling, parking, amenities, and neighborhood context?**

LocaLens does not send this question directly to an LLM and ask it to improvise an answer.

Instead, the system follows an evidence-controlled decision flow:

```text
User housing question
        |
        v
Intent + address resolution
        |
        v
Relevant domains selected
        |
        +---------------------------+
        |            |              |
        v            v              v
    Mobility     Education       Safety
        |            |              |
        +------+-----+------+-------+
               |
               v
     Deterministic evidence
               |
               v
       Evidence states
 KNOWN / PARTIAL / UNAVAILABLE
               |
               v
       Validated context
               |
               v
              LLM
               |
               v
      Grounding / release gates
               |
          +----+----+
          |         |
       ACCEPT     ABSTAIN
          |
          v
 Grounded decision support
```

If transit evidence is available but a requested neighborhood indicator cannot be established, the missing information is not silently invented. The supported evidence can still be used while the unsupported portion remains explicitly unavailable or causes the system to abstain when it materially affects the decision.

This separation between **evidence retrieval**, **decision context**, and **language generation** is central to the architecture.

---

## Reliability model

LocaLens explicitly represents evidence states:

```text
KNOWN
PARTIAL
UNAVAILABLE
NOT_APPLICABLE
```

The system can also choose among controlled outcomes such as:

```text
ACCEPT
RETRY
CLARIFY
ABSTAIN
```

Abstention is treated as a valid behavior when the available evidence cannot support a reliable answer.

---

## Validation results

Historically reported private-project results (not independently verifiable from this showcase):

| Validation | Result |
|---|---:|
| Python regression suite | **261 passed** |
| P6 failure / complexity suite | **24 / 24 PASS** |
| P7 security block 2 | **8 / 8 PASS** |
| P7 security block 3 | **8 / 8 PASS** |
| P10 regression gate | **4 / 4 PASS** |
| Unsafe answer-release signals in P6 | **0** |
| Docker MCP mobility smoke test | **PASS** |
| MCP / in-process mobility parity | **PASS** |

See [Evaluation Strategy](docs/evaluations.md).

---

## Security engineering

The project includes deterministic evaluations covering prompt-injection and tool-boundary behavior, including:

- attack-content leakage
- inappropriate tool execution
- duplicate tool calls
- controlled error handling
- answer-release safety
- least-privilege tool behavior

See [Security](docs/security.md).

---

## Performance engineering

A dedicated performance phase investigated MCP subprocess overhead under concurrency.

The work included:

1. concurrent load baselines;
2. MCP vs direct-service ablation;
3. business-payload parity validation;
4. full ProfileBuilder A/B testing;
5. complete non-regression validation before promotion.

The experimental path achieved parity, but performance gains varied across runs. The optimization was therefore **kept isolated rather than promoted automatically**.

This is intentional engineering discipline:

> **Measure first. Prove parity. Protect the stable runtime. Promote only repeatable improvements.**

See [Performance Engineering](docs/performance.md).

---

## Technical stack

- Python
- Docker / Docker Compose
- Model Context Protocol (MCP)
- LLM APIs
- Agentic orchestration
- Structured tool calling
- OpenTripPlanner
- GTFS
- OpenStreetMap
- Geospatial data processing
- Automated evaluation pipelines
- Prompt-injection testing
- Evidence / provenance contracts
- Observability
- Performance benchmarking
- Git-based experimental isolation

---

## Engineering signals demonstrated

LocaLens is intended to demonstrate more than prompt construction or a thin LLM wrapper.

The project includes work in:

- AI-system architecture
- tool orchestration
- deterministic + generative hybrid systems
- context engineering
- MCP design
- evidence grounding
- hallucination mitigation
- failure engineering
- security evaluation
- regression gating
- observability
- performance engineering
- geospatial/data integration
- containerized runtime design
- architectural trade-off analysis

---

## Repository policy

This public repository intentionally excludes:

- production source code
- internal prompts
- private datasets
- credentials and secrets
- proprietary implementation details

The full implementation is maintained privately.

For technical interviews, architecture walkthroughs and selected code reviews can be provided in a controlled setting.

---

## Documentation

- [Architecture](docs/architecture.md)
- [Evaluation Strategy](docs/evaluations.md)
- [Security](docs/security.md)
- [Performance Engineering](docs/performance.md)
- [Engineering Decisions](docs/engineering-decisions.md)

---

## Project status

**Runtime validation:** historically reported from the private implementation  
**Implementation:** private; current deployment status not established here  
**Public showcase:** documentation-only  
**Primary goal:** demonstrate production-oriented AI engineering with evidence, evaluation, and controlled failure behavior.

## Recent Engineering Improvements — September 2026

LocaLens has evolved beyond its original architectural showcase, with additional engineering work across residential intelligence, application reliability, and operational visibility.

### Residential Intelligence and User Experience

- Expanded English-language school support.
- Improved residential address resolution.
- Refined school-related mobility services.
- Enhanced Streamlit user-interface workflows.

### Profile Construction and Caching

The application includes section-based residential profile construction, specialized tool invocation, and session-level caching through `SessionProfileCache`.

Recent engineering work also introduced changes related to parallel profile building. No quantified latency improvement is claimed.

### Observability and Diagnostics

An execution-tracing subsystem supports structured event recording, elapsed-time measurement, trace persistence, and failure investigation.

Key components include `ExecutionTrace` and `JsonlTraceStore`.

### Continuous Integration

Recent work expanded automated checks covering residential mobility, school-language handling, address-related workflows, interface behavior, and Streamlit startup.

Cloud-compatible CI checks are separated from tests that require local datasets.

### Engineering Scope

These improvements are based on the current private implementation and its September 2026 development history. The public showcase does not expose the private residential application source code.
