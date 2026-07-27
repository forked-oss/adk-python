# DevServer Exposes Debug, Eval, and Test-Runner Endpoints via adk web

## Summary

`adk web` uses `DevServer` which registers debug trace endpoints, evaluation APIs, builder file writes, and a pytest-spawning test runner under `/dev/` paths without authentication.

## Evidence

- `adk-python@49fdc26:src/google/adk/cli/fast_api.py:569-571` (DevServer selection)
- `adk-python@49fdc26:src/google/adk/cli/dev_server.py:198-744` (dev endpoints)
- Docstring warning at `dev_server.py:207-208`

## Impact

Information disclosure, arbitrary test file writes (create_test sanitizes basename; other endpoints do not), pytest execution.

## CWE and CVSS

- **CWE:** CWE-306
- **CVSS 4.0:** **7.5 (High)**

## Remediation

Never bind DevServer to non-loopback without auth; split dev-only routes behind feature flag.

## Structured Evidence Record

```json
{"id": "FIND-PY-003", "truth": "confirmed", "evidence": ["adk-python@49fdc26:src/google/adk/cli/dev_server.py:497"]}
```
