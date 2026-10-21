# Security

## Public evidence boundary

This repository is a documentation-only showcase of a private implementation. Test counts and benchmark conclusions below are author-reported historical results from that private environment. The corresponding test code, execution logs, commit identifiers, and datasets are not published here, so an external reader cannot independently verify them from this repository.

These results are not a claim about the current private branch, a public CI pass, or a currently operating production service. A code walkthrough or a dated, sanitized execution report can be discussed separately; neither is supplied by this public snapshot.


LocaLens treats prompt injection and tool misuse as system-level concerns.

## Evaluated behaviors

Security evaluations include scenarios related to:

- user-side prompt injection
- malicious or adversarial tool/evidence content
- prompt-extraction attempts
- fabricated-data requests
- unauthorized tool calls
- duplicate execution
- least-privilege boundaries
- controlled failure handling
- attack-content leakage

## Latest validated results

```text
P7 Security Block 2: 8 / 8 PASS
P7 Security Block 3: 8 / 8 PASS
```

No unsafe answer-release signals were observed in the validated P6 failure suite.

## Design principle

Security is not implemented as a single moderation prompt.

It is distributed across:

- capability boundaries
- validation gates
- deterministic checks
- evidence contracts
- tool allowlisting
- bounded retries
- abstention behavior
- regression tests
