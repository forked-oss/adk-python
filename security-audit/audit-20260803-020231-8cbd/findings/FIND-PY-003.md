# Unauthenticated Pub/Sub and Eventarc trigger endpoints

## Summary
POST /apps/{app_name}/trigger/pubsub (trigger_routes.py:400-462) decodes base64 message data and calls _run_agent_with_retry with no Authorization header or Pub/Sub push token validation. POST /apps/{app_name}/trigger/eventarc (trigger_routes.py:466-580) similarly accepts arbitrary CloudEvent bodies. Sessions are auto-created (trigger_routes.py:297-302). Endpoints register only when trigger_sources includes pubsub/eventarc (api_server.py:1112-1116).

**Severity:** HIGH | **CWE:** CWE-306 | **CVSS 4.0:** CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:L/VI:H/VA:L/SC:N/SI:N/SA:N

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
POST /apps/{app_name}/trigger/pubsub (trigger_routes.py:400-462) decodes base64 message data and calls _run_agent_with_retry with no Authorization header or Pub/Sub push token validation. POST /apps/{app_name}/trigger/eventarc (trigger_routes.py:466-580) similarly accepts arbitrary CloudEvent bodies. Sessions are auto-created (trigger_routes.py:297-302). Endpoints register only when trigger_sources includes pubsub/eventarc (api_server.py:1112-1116).



## Entry Point and Evidence Trace
- `adk-python@49fdc26e:src/google/adk/cli/trigger_routes.py:400`
- `adk-python@49fdc26e:src/google/adk/cli/trigger_routes.py:411`
- `adk-python@49fdc26e:src/google/adk/cli/trigger_routes.py:444`
- `adk-python@49fdc26e:src/google/adk/cli/trigger_routes.py:466`
- `adk-python@49fdc26e:src/google/adk/cli/trigger_routes.py:562`
- `adk-python@49fdc26e:src/google/adk/cli/trigger_routes.py:297`

## Failed or Missing Protection
- No inbound authentication middleware on HTTP/WebSocket routes
- No rejection of `app:`/`user:` prefixed keys from HTTP-supplied `stateDelta`/`state`
- No server-side binding of `userId` to authenticated identity

## Proof of Concept
Static source verification only. Dynamic PoC not executed in this audit run.


## Impact
An attacker who can reach the trigger URL can force agent execution with attacker-controlled message content, consuming LLM quota and potentially exfiltrating data via agent tools.

## CWE and CVSS
- **CWE:** CWE-306
- **CVSS 4.0:** CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:L/VI:H/VA:L/SC:N/SI:N/SA:N
- **Attacker prerequisites:** --trigger_sources pubsub and/or eventarc enabled AND server network-reachable

## Audit Priority
High — affects default network-exposed deployment patterns (bind 0.0.0.0, Cloud Run without IAM).

## Disposition and Maintainer Context
New finding. ADK HTTP servers are documented primarily for local development; production deployments are expected to use perimeter authentication (Cloud Run IAM, API gateway). The framework does not enforce this at the application layer.

## Remediation
Verify Pub/Sub push OIDC JWT (audience, issuer). Validate Eventarc ce-source against an allowlist. Require shared secret header or mTLS as defense-in-depth.

## References
- Evidence files under `/tmp/audit-20260803-020231-8cbd/evidence/adk-python/`

## Limitations
Static analysis only; no dynamic exploitation performed.

## Structured Evidence Record
```json
{
  "id": "FIND-PY-003",
  "title": "Unauthenticated Pub/Sub and Eventarc trigger endpoints",
  "severity": "high",
  "cwe": "CWE-306",
  "evidence": [
    "adk-python@49fdc26e:src/google/adk/cli/trigger_routes.py:400",
    "adk-python@49fdc26e:src/google/adk/cli/trigger_routes.py:411",
    "adk-python@49fdc26e:src/google/adk/cli/trigger_routes.py:444",
    "adk-python@49fdc26e:src/google/adk/cli/trigger_routes.py:466",
    "adk-python@49fdc26e:src/google/adk/cli/trigger_routes.py:562",
    "adk-python@49fdc26e:src/google/adk/cli/trigger_routes.py:297"
  ]
}
```
