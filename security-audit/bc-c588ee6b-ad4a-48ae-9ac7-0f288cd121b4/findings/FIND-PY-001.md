# Unauthenticated ApiServer exposes agent execution and session APIs

## Summary
`ApiServer` FastAPI application registers `/run`, `/run_sse`, `/run_live`, session, artifact, memory, and eval endpoints without authentication middleware.

## Affected Repository and Revision
- Repository: forked-oss/adk-python
- Revision: 49fdc26e40018a268da43803d555151dafe988b8

## Technical Details
- `src/google/adk/cli/api_server.py:1558-1624` — `/run` and `/run_sse` without auth
- Auth under `src/google/adk/auth/` applies to tool OAuth, not HTTP API

Evidence: `adk-python@49fdc26e:src/google/adk/cli/api_server.py:1558`

## Impact
Unauthorized agent execution and session/artifact access when server is network-reachable.

## CWE and CVSS
- CWE-306
- CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N (8.7 High)

## Remediation
Add API authentication layer; document required network controls for `adk api_server`.
