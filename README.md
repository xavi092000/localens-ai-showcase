# LocaLens AI

### Evidence-grounded residential intelligence & agentic operations

LocaLens helps people compare residential locations in Montréal using transportation, education, neighborhood and other local evidence. It combines deterministic geospatial services with an AI orchestration layer that selects relevant tools, builds validated context and produces grounded answers.

A complementary **Operations Agent (AIOps)** monitors the application, diagnoses incidents and coordinates human-approved GitHub actions.

> The LLM is not the factual authority. Validated evidence is.

**Two capabilities, one platform:** residential decision intelligence and controlled operational automation.

[Architecture](docs/architecture.md) · [Evaluation](docs/evaluations.md) · [Security](docs/security.md) · [Performance](docs/performance.md) · [Engineering decisions](docs/engineering-decisions.md)


## Application walkthrough

Real screenshots of the local Streamlit application, using two
public Montreal locations as demonstration inputs.

![Metro access comparison](docs/screenshots/04-analysis-overview.png)

The mobility comparison reports estimated metro access times.
The work section explicitly returns Not Applicable when no
work address is supplied.

- [Guided welcome and school-language selection](docs/screenshots/01-welcome.png)
- [Address comparison form](docs/screenshots/03-address-comparison.png)
- [Mobility comparison and evidence limitations](docs/screenshots/04-analysis-overview.png)

These screenshots illustrate the actual local application workflow,
not a production deployment or a complete evaluation of all MCP domains.

## Engineering results

| Residential intelligence | Operational intelligence |
| --- | --- |
| **261** Python regression tests passed | **166/166** targeted Operations Agent checks passed |
| **24/24** failure and complexity scenarios passed | Human-approved GitHub issue lifecycle |
| **16/16** checks across two security blocks | Controlled AWS EC2 demonstration, October 2026 |
| **4/4** regression gates passed | Persistent incident and approval state |

*Scope: historical, author-reported results from the private implementation. The 166 checks come from the December 29, 2026 targeted offline audit. These are not public CI results or evidence of production-scale reliability.*

## 1. Product & decision workflow

**Example user question**

> Which of two Montréal addresses better fits my daily life, considering public transit, commuting, schools, amenities, cycling and other neighborhood indicators?

LocaLens resolves the locations and intent, selects the applicable domain capabilities, retrieves or computes evidence and builds a context specific to the question. The LLM interprets the validated context instead of generating unsupported local facts. If evidence is insufficient, the system can clarify, retry or abstain.

The Streamlit application supports residential profile construction and address comparisons. Its September 2026 development history includes English-language school support, improved address resolution, refined school mobility services and UI improvements.

## 2. Platform architecture

```mermaid
flowchart TB
    U["User · Streamlit"] --> A
    subgraph DI["Residential decision intelligence"]
      A["Gate A · intent and context resolution"] --> B["Python orchestrator · capability selection"]
      B --> C["Profile evidence planning / MCP tools"]
      C --> D["Deterministic domain services"]
      S["Local geospatial and public-data sources · OTP / GTFS / OSM"] --> D
      D --> E["Evidence contract · provenance · context validation"]
      E --> F["LLM · grounded generation"]
      F --> G{"Gate B · release decision"}
      G -->|Accept| H["User response"]
      G -->|Retry / clarify / abstain| I["Controlled alternative outcome"]
    end
    subgraph OPS["Operations Agent · AIOps"]
      P["Streamlit / OTP / Docker health probes"] --> Q["Incident rules & diagnostic agent"]
      Q --> R["Structured proposal · validation"]
      R --> T{"Human approval & action policy"}
      T -->|Approved and valid| V["GitHub issue adapter"]
      T -->|Denied or uncertain| W["No mutation"]
      V --> X["Persistent incident / approval state"]
      X --> Q
    end
    U -. "Health monitoring" .-> P
    S -. "OTP health monitoring" .-> P
```

The architecture deliberately separates semantic reasoning from mechanically verifiable controls. Python enforces formal invariants, tool boundaries, bounded retries and release policies; the language model handles semantic interpretation and judgment.

## 3. Specialized MCP capabilities

Model Context Protocol (MCP) defines explicit boundaries between the orchestrator and specialized services. The underlying domain code computes or retrieves evidence independently of the LLM.

| Capability | Decision context |
| --- | --- |
| Mobility | Transit, metro access, work commute and school mobility |
| School | Address-based school assignment and language-related resolution |
| Education | School-related indicators and educational context |
| Safety | Available safety indicators and their limitations |
| Amenities | Access to daily-life services |
| Cycling | Cycling infrastructure |
| Parking | Residential parking context |
| Neighborhood | Local characteristics and contextual indicators |

The mobility domain uses OpenTripPlanner (OTP), GTFS transit information and OpenStreetMap (OSM) geospatial data. School mobility and work commute are specialized mobility workflows rather than additional independent MCP categories.

## 4. Context engineering & evidence reliability

The orchestrator selects evidence relevant to the current interpretation, rather than sending every available fact to the model. Residential profiles are built in sections, with session-level reuse through `SessionProfileCache`. Parallel profile construction has also been explored; no quantified improvement is claimed for that change.

### Evidence contract

| State | Meaning |
| --- | --- |
| KNOWN | Evidence supports the requested information |
| PARTIAL | Only part of the requested information is supported |
| UNAVAILABLE | Required evidence could not be established |
| NOT_APPLICABLE | The requested information is not applicable |

Evidence metadata can include source, source version, update and observation timestamps, warnings and limitations.

### Controlled release decisions

| Outcome | Behavior |
| --- | --- |
| ACCEPT | Release the supported response |
| RETRY | Attempt a bounded recovery |
| CLARIFY | Request missing context |
| ABSTAIN | Do not fabricate an unsupported answer |

For example, an available transit result can remain useful when a neighborhood indicator is unavailable. The answer must disclose the limitation or abstain if that missing information is decisive.

## 5. Evaluation & security engineering

| Evaluation | Historical result |
| --- | ---: |
| Python regression suite | 261 passed |
| P6 failure / complexity (three blocks) | 24/24 PASS |
| P7 security block 2 | 8/8 PASS |
| P7 security block 3 | 8/8 PASS |
| P10 regression gate | 4/4 PASS |
| Unsafe answer-release signals observed in P6 | 0 |
| Docker MCP mobility smoke test | PASS |
| MCP / in-process mobility payload parity | PASS |

These checks cover orchestration complexity, retries, clarification, abstention, tool execution constraints, prompt-injection scenarios, attack-content leakage and controlled error behavior. Zero unsafe-release signals refers only to the evaluated P6 suite, not a universal security guarantee.

Cloud-compatible CI checks are separated from tests requiring local data. Recent CI work also covers mobility, school language, address handling, UI behavior and Streamlit startup.

See the [evaluation methodology](docs/evaluations.md) and [security design](docs/security.md).

## 6. Performance & observability

Performance experiments were designed to preserve the validated runtime:

- **Orchestration ablation (P12):** compared Python orchestration with a LangGraph alternative on a frozen workload. Both met the required correctness; the simpler Python implementation was faster in the controlled controller benchmark and retained.
- **Concurrency baseline (P13):** mobility requests tested at concurrency 1, 5, 10 and 20. Requests succeeded at all tested levels while latency increased under load.
- **MCP vs direct service:** one concurrency-20 benchmark reported p95 of approximately 66.45 seconds through MCP versus 17.93 seconds through the direct service, with no request failures in that run.
- **Parity before promotion:** business payloads matched exactly, but profile-level A/B speedups varied (approximately 2.72x, 1.20x and 1.00x in example runs). The experimental path therefore remained isolated rather than replacing the stable runtime.
- **Diagnostics:** structured execution events, elapsed-time measurements, trace persistence and failure investigation through components including `ExecutionTrace` and `JsonlTraceStore`.

These are historical controlled experiments, not current production latency or throughput guarantees.

> Measure first. Prove parity. Promote only repeatable improvements.

[Performance engineering](docs/performance.md) · [Architectural trade-offs](docs/engineering-decisions.md)

## 7. Operations Agent — AIOps

LocaLens includes an operational agent that treats incident detection, AI diagnosis and authorized execution as separate responsibilities.

```mermaid
flowchart LR
    A["Health probes"] --> B["V1 · structured observations"]
    B --> C["V2 · deterministic incident rules"]
    B --> D["V3 · LLM diagnostic proposal"]
    D --> E["Schema and evidence validation"]
    C --> F{"Approval boundary"}
    E --> F
    F -->|Approved, scoped, fresh| G["GitHub create / update / close"]
    F -->|Denied, missing or uncertain| H["Fail closed"]
    G --> I["Persistent state"]
    I --> C
```

### Operational safeguards

- Streamlit, OpenTripPlanner and Docker probes with structured health aggregation.
- Deterministic incident lifecycle, fingerprint deduplication, recovery checks and persistent state.
- Atomic state writes, inter-process locking, bounded AI budget and deduplicated diagnostics.
- Structured LLM proposals instead of unrestricted execution.
- Human approval bound to the exact action, target, incident and content; allowlisting, expiration and replay prevention.
- Separate GitHub execution and human approver identities.

### Operations Center - interactive offline demonstration

A separate Streamlit interface exercises the existing V2/V3 decision and approval logic using synthetic OTP health observations, a deterministic AI proposal fixture and an in-memory GitHub adapter. The residential application remains unchanged.

| Incident escalation | Human-approved recovery |
| --- | --- |
| ![Approval pending](docs/screenshots/ops-center/02-approval-pending.png) | ![Incident closed](docs/screenshots/ops-center/05-incident-closed.png) |

**Complete incident lifecycle**

1. [Healthy baseline](docs/screenshots/ops-center/01-healthy.png) - no mutation.
2. [Approval pending](docs/screenshots/ops-center/02-approval-pending.png) - no mutation before approval.
3. [Incident open](docs/screenshots/ops-center/03-issue-open.png) - one simulated creation.
4. [Recovery confirmed](docs/screenshots/ops-center/04-recovery-awaiting-close.png) - separate closure approval required.
5. [Incident closed](docs/screenshots/ops-center/05-incident-closed.png) - two authorized simulated mutations in total.

**Validation:** 8/8 functional tests, 1/1 interactive lifecycle test and five real Playwright screenshots completed locally on December 30, 2026.

This is an offline simulation, not live monitoring, a real LLM response or a real GitHub incident. State is session-local in this demonstration.

### Historical controlled AWS demonstration — October 15, 2026

An EC2-hosted runner received synthetic unhealthy probe results. A real LLM proposed creating a GitHub issue. The operation remained pending without mutation until a designated human approver authorized it through a GitHub comment. Execution then resumed without a second model call and created one issue in a test repository.

Scheduled operation on AWS EC2 with systemd was also documented historically. This demonstration used synthetic fault injection; it does not establish current service availability, unattended remediation or production-scale reliability.

### Targeted offline audit — December 29, 2026

| Suite | Checks passed |
| --- | ---: |
| V3 plan / AI adapter | 12/12 |
| OpenAI client with fake transport | 10/10 |
| GitHub adapter | 14/14 |
| GitHub adapter integration scenarios | 11/11 |
| GitHub CLI authentication / transport | 26/26 |
| Human approval boundary | 17/17 |
| Persistent approval store | 26/26 |
| Approval verification (SSM test doubles) | 29/29 |
| GitHub comment approval verification | 21/21 |
| **Total** | **166/166** |

External network connections and subprocess launches were blocked during this targeted audit. Provider and GitHub behavior used controlled test transports. Approval-boundary functions were invoked directly because pytest was unavailable. The audit did not rerun the historical cloud demonstration and was not a full runtime regression suite.

## 8. Technology stack

| Layer | Technologies and practices |
| --- | --- |
| Application | Python, Streamlit |
| AI | LLM APIs, structured tool calling, MCP, Python orchestration, context engineering |
| Data & geospatial | OpenTripPlanner, GTFS, OpenStreetMap, deterministic domain services |
| Reliability | Evidence contracts, validation gates, security and regression evaluations |
| Operations | Docker, Docker Compose, execution tracing, incident state, GitHub issue automation |
| Cloud demonstration | AWS EC2, systemd, human-approved execution |

## 9. Scope & evidence

This public repository is a technical showcase of a **private implementation**. It documents architecture, methodology, engineering decisions and selected historical results. Source code, private datasets, internal prompts, credentials and raw test execution logs are not published.

The reported results cannot be independently reproduced from this documentation-only snapshot; they are not a current CI pass, a production deployment claim or a production-scale performance guarantee. A controlled architecture walkthrough or selected code review can be discussed separately.

## Technical documentation

- [Architecture and evidence contracts](docs/architecture.md)
- [Evaluation strategy](docs/evaluations.md)
- [Security engineering](docs/security.md)
- [Performance engineering](docs/performance.md)
- [Engineering decisions](docs/engineering-decisions.md)
