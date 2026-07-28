# Cross-session state injection via HTTP state_delta

## Summary
HTTP handlers pass client `state_delta` to `runner.run_async` and session patch endpoints create events with caller-controlled `state_delta`. `InMemorySessionService.create_session` and event append paths route `app:`/`user:` keys to cross-session stores.

## Affected Repository and Revision
- Repository: forked-oss/adk-python
- Revision: 49fdc26e40018a268da43803d555151dafe988b8

## Technical Details
- `api_server.py:1583` — `state_delta=req.state_delta` on run
- `api_server.py:1309` — session patch uses `req.state_delta`
- `in_memory_session_service.py:121-129` — extracts app/user deltas on create

Evidence: `adk-python@49fdc26e:src/google/adk/cli/api_server.py:1583`, `adk-python@49fdc26e:src/google/adk/sessions/in_memory_session_service.py:121`

## Impact
Cross-session state poisoning affecting all users/sessions for an app.

## CWE and CVSS
- CWE-284
- CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:L/VI:H/VA:N/SC:N/SI:H/SA:N (8.2 High)

## Remediation
Filter HTTP-sourced state deltas to session-scoped keys only.
