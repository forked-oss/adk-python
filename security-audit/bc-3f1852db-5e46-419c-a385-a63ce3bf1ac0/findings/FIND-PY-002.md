# Cross-session state injection via HTTP state_delta

## Summary
Clients inject arbitrary state including scoped prefixes via `RunAgentRequest.state_delta`, session PATCH, and session creation `state`/`events`.

## Affected Repository and Revision
- Repository: forked-oss/adk-python
- Revision: 49fdc26e40018a268da43803d555151dafe988b8

## Technical Details
- `adk-python@49fdc26e:src/google/adk/cli/api_server.py:451,1583,1663` — state_delta to runner
- `adk-python@49fdc26e:src/google/adk/cli/api_server.py:1306-1315` — PATCH creates event with state_delta
- `adk-python@49fdc26e:src/google/adk/cli/api_server.py:1249-1258` — session create with state/events
- `adk-python@49fdc26e:src/google/adk/runners.py:808-812` — runner applies delta

## Impact
Cross-session agent behavior manipulation via global state keys.

## CWE and CVSS
- CWE-639
- CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:L/VI:H/VA:N/SC:N/SI:H/SA:N — 8.2 (High)

## Remediation
Validate state_delta keys at HTTP boundary; reject app:/user: from untrusted callers.

## References
- Evidence: `adk-python@49fdc26e:src/google/adk/cli/api_server.py:1309`
