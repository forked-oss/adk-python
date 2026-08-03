# Unauthenticated ApiServer exposes agent execution and session APIs

## Summary
POST /run and POST /run_sse accept RunAgentRequest with unauthenticated user_id/session_id and invoke runner.run_async. WebSocket /run_live accepts connections after optional origin check only. Session CRUD at /apps/{app_name}/users/{user_id}/sessions/* has no Depends() auth. When --gemini_enterprise_app_name is set, POST /api/reasoning_engine exposes AdkApp class methods without auth. cli_deploy.py defaults Docker CMD to --host=0.0.0.0, making the unauthenticated API network-reachable in container deployments.

**Severity:** HIGH | **CWE:** CWE-306 | **CVSS 4.0:** CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N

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
POST /run and POST /run_sse accept RunAgentRequest with unauthenticated user_id/session_id and invoke runner.run_async. WebSocket /run_live accepts connections after optional origin check only. Session CRUD at /apps/{app_name}/users/{user_id}/sessions/* has no Depends() auth. When --gemini_enterprise_app_name is set, POST /api/reasoning_engine exposes AdkApp class methods without auth. cli_deploy.py defaults Docker CMD to --host=0.0.0.0, making the unauthenticated API network-reachable in container deployments.



## Entry Point and Evidence Trace
- `adk-python@49fdc26e:src/google/adk/cli/api_server.py:1558`
- `adk-python@49fdc26e:src/google/adk/cli/api_server.py:1624`
- `adk-python@49fdc26e:src/google/adk/cli/api_server.py:1720`
- `adk-python@49fdc26e:src/google/adk/cli/api_server.py:1186`
- `adk-python@49fdc26e:src/google/adk/cli/api_server.py:1270`
- `adk-python@49fdc26e:src/google/adk/cli/fast_api.py:841`
- `adk-python@49fdc26e:src/google/adk/cli/cli_deploy.py:733`

## Failed or Missing Protection
- No inbound authentication middleware on HTTP/WebSocket routes
- No rejection of `app:`/`user:` prefixed keys from HTTP-supplied `stateDelta`/`state`
- No server-side binding of `userId` to authenticated identity

## Proof of Concept
Static source verification only. Dynamic PoC not executed in this audit run.


## Impact
Any network client reaching an exposed ADK server can execute agents, read/write arbitrary sessions (given or guessed IDs), access artifacts, and invoke Gemini Enterprise reasoning endpoints.

## CWE and CVSS
- **CWE:** CWE-306
- **CVSS 4.0:** CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N
- **Attacker prerequisites:** Server bound to non-loopback interface or reachable via network

## Audit Priority
High — affects default network-exposed deployment patterns (bind 0.0.0.0, Cloud Run without IAM).

## Disposition and Maintainer Context
New finding. ADK HTTP servers are documented primarily for local development; production deployments are expected to use perimeter authentication (Cloud Run IAM, API gateway). The framework does not enforce this at the application layer.

## Remediation
Add authentication middleware (API key, JWT, or mTLS) before production exposure. Bind to 127.0.0.1 for local dev. Place Cloud Run behind IAM (--no-allow-unauthenticated) or an authenticated API gateway.

## References
- Evidence files under `/tmp/audit-20260803-020231-8cbd/evidence/adk-python/`

## Limitations
Static analysis only; no dynamic exploitation performed.

## Structured Evidence Record
```json
{
  "id": "FIND-PY-001",
  "title": "Unauthenticated ApiServer exposes agent execution and session APIs",
  "severity": "high",
  "cwe": "CWE-306",
  "evidence": [
    "adk-python@49fdc26e:src/google/adk/cli/api_server.py:1558",
    "adk-python@49fdc26e:src/google/adk/cli/api_server.py:1624",
    "adk-python@49fdc26e:src/google/adk/cli/api_server.py:1720",
    "adk-python@49fdc26e:src/google/adk/cli/api_server.py:1186",
    "adk-python@49fdc26e:src/google/adk/cli/api_server.py:1270",
    "adk-python@49fdc26e:src/google/adk/cli/fast_api.py:841",
    "adk-python@49fdc26e:src/google/adk/cli/cli_deploy.py:733"
  ]
}
```
