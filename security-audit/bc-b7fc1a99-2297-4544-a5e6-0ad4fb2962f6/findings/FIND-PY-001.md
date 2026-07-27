# Production HTTP API Lacks Authentication

## Summary

`ApiServer` registers `/run`, `/run_sse`, `/run_live`, session management, artifacts, and memory endpoints without API key, JWT, or session authentication.

## Affected Repository and Revision

- Repository: forked-oss/adk-python
- Revision: `49fdc26e40018a268da43803d555151dafe988b8`

## Evidence

`adk-python@49fdc26:src/google/adk/cli/api_server.py:1120-1720` — production endpoint registration with no auth dependency.

`_OriginCheckMiddleware` (`api_server.py:288-345`) mitigates DNS rebinding to loopback but does not authenticate callers.

## Impact

Full agent execution and data access when server is network-reachable.

## CWE and CVSS

- **CWE:** CWE-306
- **CVSS 4.0:** **8.7 (High)** — Critical audit priority.

## Remediation

Add FastAPI authentication dependencies; document production deployment requirements.

## Structured Evidence Record

```json
{"id": "FIND-PY-001", "truth": "confirmed", "severity": "critical", "evidence": ["adk-python@49fdc26:src/google/adk/cli/api_server.py:1558"]}
```
