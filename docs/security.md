# Security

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
