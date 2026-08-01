# Unauthenticated ApiServer exposes agent execution and session APIs

## Summary
`ApiServer` FastAPI application exposes agent execution, session management, artifacts, memory, and health endpoints without authentication. `user_id` is an unauthenticated path parameter.

## Affected Repository and Revision
- Repository: forked-oss/adk-python
- Revision: 49fdc26e40018a268da43803d555151dafe988b8

## Technical Details
- `adk-python@49fdc26e:src/google/adk/cli/api_server.py:1558,1624,1720` — `/run`, `/run_sse`, `/run_live` without auth Depends
- `adk-python@49fdc26e:src/google/adk/cli/api_server.py:1186-1270` — session CRUD
- `adk-python@49fdc26e:src/google/adk/cli/api_server.py:318-321` — origin middleware bypass when Origin absent
- No `HTTPBearer`, API key, or JWT validation in api_server.py

## Impact
Unauthorized agent execution, cross-user session/artifact access.

## CWE and CVSS
- CWE-306
- CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N — 8.7 (High)

## Remediation
Add authentication middleware; bind to localhost in dev; use reverse proxy auth in production.

## References
- Evidence: `adk-python@49fdc26e:src/google/adk/cli/api_server.py:1558`
