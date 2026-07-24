# Unauthenticated Agent Execution and Session API

## Summary
The ADK Python API server exposes agent execution, session management, artifact access, and memory operations without application-level authentication.

## Affected Repository and Revision
forked-oss/adk-python @ `49fdc26e40018a268da43803d555151dafe988b8`

## Threat Scenario
Any network client reaching the server can invoke agents, read/write sessions for arbitrary `user_id`, and access artifacts.

## Entry Point and Evidence Trace
- `POST /run` — `api_server.py:1558`
- `POST /run_sse` — `api_server.py:1624`
- Session CRUD — `api_server.py:1186-1318`
- No `Depends()`, API key, or auth middleware in `api_server.py` or `fast_api.py`

## Impact
Full agent invocation, LLM cost abuse, data exfiltration via tools, cross-user session access when IDs known.

## CWE and CVSS
CWE-306 Missing Authentication; CVSS 4.0 High 8.7 (`AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:L/VA:L/SC:N/SI:N/SA:N`)

## Remediation
Add authentication middleware; bind `user_id` to authenticated principal; deploy behind authenticated reverse proxy.
