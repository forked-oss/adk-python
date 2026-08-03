# Cross-scope state injection via HTTP state_delta

## Summary
RunAgentRequest.state_delta is passed directly to runner.run_async (api_server.py:1583). PATCH /sessions/{id} creates an Event with EventActions(state_delta=req.state_delta) (api_server.py:1306-1315). runners.py:808-812 appends user events with unvalidated state_delta. extract_state_delta (_session_util.py:50-55) splits keys by app:/user: prefixes into global scopes with no caller authorization check.

**Severity:** HIGH | **CWE:** CWE-639 | **CVSS 4.0:** CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:L/VI:H/VA:N/SC:N/SI:H/SA:N

## Affected Repository and Revision
- Repository: https://github.com/forked-oss/adk-python
- Revision: `49fdc26e40018a268da43803d555151dafe988b8`

## Affected Feature
ADK HTTP server and session state management

## Threat Scenario
An unauthenticated network attacker (or malicious web page via CORS/WebSocket) reaches the ADK development or production HTTP server and exploits missing authentication and/or state-scope controls.

## Root Cause
Server endpoints accept client-supplied identity (`user_id`, `session_id`) and state mutations without binding to an authenticated principal or validating state key scopes.

## Technical Details
RunAgentRequest.state_delta is passed directly to runner.run_async (api_server.py:1583). PATCH /sessions/{id} creates an Event with EventActions(state_delta=req.state_delta) (api_server.py:1306-1315). runners.py:808-812 appends user events with unvalidated state_delta. extract_state_delta (_session_util.py:50-55) splits keys by app:/user: prefixes into global scopes with no caller authorization check.



## Entry Point and Evidence Trace
- `adk-python@49fdc26e:src/google/adk/cli/api_server.py:451`
- `adk-python@49fdc26e:src/google/adk/cli/api_server.py:1309`
- `adk-python@49fdc26e:src/google/adk/cli/api_server.py:1583`
- `adk-python@49fdc26e:src/google/adk/cli/api_server.py:1663`
- `adk-python@49fdc26e:src/google/adk/runners.py:808`
- `adk-python@49fdc26e:src/google/adk/sessions/_session_util.py:43`

## Failed or Missing Protection
- No inbound authentication middleware on HTTP/WebSocket routes
- No rejection of `app:`/`user:` prefixed keys from HTTP-supplied `stateDelta`/`state`
- No server-side binding of `userId` to authenticated identity

## Proof of Concept
Static source verification only. Dynamic PoC not executed in this audit run.


## Impact
An unauthenticated caller can inject app:-scoped or user:-scoped state keys that affect all sessions under the same app or user, altering agent instructions, tool behavior, or workflow routing for other clients.

## CWE and CVSS
- **CWE:** CWE-639
- **CVSS 4.0:** CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:L/VI:H/VA:N/SC:N/SI:H/SA:N
- **Attacker prerequisites:** Same as FIND-PY-001 (network-reachable unauthenticated API)

## Audit Priority
High — affects default network-exposed deployment patterns (bind 0.0.0.0, Cloud Run without IAM).

## Disposition and Maintainer Context
New finding. ADK HTTP servers are documented primarily for local development; production deployments are expected to use perimeter authentication (Cloud Run IAM, API gateway). The framework does not enforce this at the application layer.

## Remediation
Validate state_delta keys at the HTTP boundary. Reject or strip app: and user: prefixed keys from unauthenticated callers. Optionally require authenticated identity matching user_id for user-scoped writes.

## References
- Evidence files under `/tmp/audit-20260803-020231-8cbd/evidence/adk-python/`

## Limitations
Static analysis only; no dynamic exploitation performed.

## Structured Evidence Record
```json
{
  "id": "FIND-PY-002",
  "title": "Cross-scope state injection via HTTP state_delta",
  "severity": "high",
  "cwe": "CWE-639",
  "evidence": [
    "adk-python@49fdc26e:src/google/adk/cli/api_server.py:451",
    "adk-python@49fdc26e:src/google/adk/cli/api_server.py:1309",
    "adk-python@49fdc26e:src/google/adk/cli/api_server.py:1583",
    "adk-python@49fdc26e:src/google/adk/cli/api_server.py:1663",
    "adk-python@49fdc26e:src/google/adk/runners.py:808",
    "adk-python@49fdc26e:src/google/adk/sessions/_session_util.py:43"
  ]
}
```
