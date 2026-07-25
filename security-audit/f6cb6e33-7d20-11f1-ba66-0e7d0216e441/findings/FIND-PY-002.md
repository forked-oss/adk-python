# Unauthenticated Agent Execution API

## Summary

`ApiServer` exposes `/run`, `/run_sse`, and session management without authentication. Attackers can create sessions with arbitrary `user_id` and inject events.

## Affected Repository and Revision

- Repository: forked-oss/adk-python @ `49fdc26e`

## Entry Point and Evidence Trace

1. `adk-python@49fdc26e:src/google/adk/cli/api_server.py:1558` — `POST /run`
2. `adk-python@49fdc26e:src/google/adk/cli/api_server.py:1237` — session create with arbitrary `user_id`
3. `adk-python@49fdc26e:src/google/adk/cli/api_server.py:1256` — event injection via request body

## Impact

Enables FIND-PY-001 exploit chain; unauthorized agent execution and session IDOR.

## CWE and CVSS

- CWE-306 — **High (8.7)**

## Remediation

Add API authentication middleware or require authenticated reverse proxy.
