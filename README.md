# LocaLens AI

## Public evidence boundary

This repository is a documentation-only showcase of a private implementation. Test counts and benchmark conclusions below are author-reported historical results from that private environment. The corresponding test code, execution logs, commit identifiers, and datasets are not published here, so an external reader cannot independently verify them from this repository.

These results are not a claim about the current private branch, a public CI pass, or a currently operating production service. A code walkthrough or a dated, sanitized execution report can be discussed separately; neither is supplied by this public snapshot.


> Evidence-grounded AI decision-support for residential location intelligence in Montréal.

LocaLens is a production-oriented AI engineering project that combines deterministic local-data services, geospatial routing, Model Context Protocol (MCP) tools, agentic orchestration, evidence-aware generation, reliability gates, security evaluations, observability, and regression testing.

The project combines two complementary components: residential Decision Intelligence and an Operations Agent for monitoring and human-approved incident management.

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

## LocaLens Operations Agent — Agentic Operations & AIOps

The residential decision platform is complemented by an Operations Agent designed to monitor application health, diagnose incidents and coordinate authorized operational actions. The two capabilities are part of the same LocaLens project.

```mermaid
flowchart TD
    A["Streamlit / OTP / Docker health probes"] --> B["V1 · Structured observations"]
    B --> C["V2 · Deterministic rules and incident lifecycle"]
    B --> D["V3 · LLM diagnostic proposal"]
    D --> E["Schema and evidence validation"]
    C --> F["Approval boundary"]
    E --> F
    F -->|Approved, scoped and fresh| G["GitHub issue create / update / close"]
    F -->|Denied, missing or uncertain| H["Fail closed / no mutation"]
    G --> I["Persistent incident and approval state"]
    I --> C
```

### Operational safeguards

- Health probes for Streamlit, OpenTripPlanner and Docker; structured status aggregation.
- Deterministic incident rules, fingerprint-based deduplication, recovery checks and persistent state.
- Atomic state writes and inter-process locking; bounded AI budget and deduplicated diagnostics.
- Structured LLM proposals, rather than unrestricted model-driven execution.
- Human approval bound to the exact action, target, incident and content; allowlist checks, expiration, replay prevention and fail-closed handling.
- Separate GitHub execution identity and human approver identity; controlled issue creation, update and closure through the adapter.

### Validation evidence

A targeted offline re-audit of exported Operations Agent source on December 29, 2026 (Montréal) executed the following checks. Network connections and external subprocess launches were blocked; provider and GitHub tests used controlled test transports.

| Test suite | Result |
|---|---:|
| V3 plan / AI adapter | 12/12 |
| OpenAI client with fake transport | 10/10 |
| GitHub adapter | 14/14 |
| GitHub adapter integration scenarios | 11/11 |
| GitHub CLI authentication / transport checks | 26/26 |
| Human approval boundary (direct test-function execution) | 17/17 |
| Persistent approval store | 26/26 |
| Approval verification (SSM test doubles) | 29/29 |
| GitHub comment approval verification | 21/21 |
| **Total targeted checks** | **166/166** |

These are author-reported targeted checks, not a complete runtime regression suite or a public CI result. The private source and raw execution logs are not distributed here. The approval boundary tests were invoked directly because pytest was not available in the audit environment.

### Historical controlled cloud demonstration

The private project README records a demonstration on October 15, 2026: an EC2-hosted runner received synthetic unhealthy probe results; a real LLM proposed creating an issue; the proposed operation remained pending with no mutation until a designated human approver authorized it through a GitHub comment. The action then resumed without a second model call, and one issue was created in a test repository.

This is a historical, author-reported controlled demonstration with synthetic fault injection. It was not rerun during the offline audit, and the private issue and raw cloud evidence are not linked publicly. Scheduled operation on EC2 with systemd was documented historically; ongoing availability, unattended production incident remediation and reliability at scale are not established.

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
- Agentic Operations / AIOps, GitHub issue automation, AWS EC2 and systemd (historical controlled demonstration)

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
- operational agents, incident lifecycle, human approval gates and fail-closed execution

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

