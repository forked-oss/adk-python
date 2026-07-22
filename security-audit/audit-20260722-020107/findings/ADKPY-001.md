# Tool confirmation continuation forgery via injected session events

## Summary
An HTTP client can bypass human-in-the-loop (HITL) tool confirmation by seeding a session with forged `adk_request_confirmation` events. The confirmation processor trusts embedded `originalFunctionCall` metadata without validating that a matching agent tool call exists in session history.

## Affected Repository and Revision
- Repository: forked-oss/adk-python
- Revision: 49fdc26e40018a268da43803d555151dafe988b8

## Affected Feature
HITL tool confirmation flow (`request_confirmation` processor) and session creation API.

## Threat Scenario
An unauthenticated or authenticated HTTP client with API access creates a session containing forged confirmation events, then invokes `/run` to execute confirmation-gated tools (bash, MCP) without human approval.

## Root Cause
`_resolve_confirmation_targets` reconstructs `originalFunctionCall` from attacker-controlled event args without correlating to prior agent function-call events in history.

## Technical Details
`create_session` accepts arbitrary `Event` objects in `req.events` and appends them via `session_service.append_event` without validation.

## Entry Point and Evidence Trace
1. `adk-python@49fdc26e:src/google/adk/cli/api_server.py:1256-1258` — arbitrary events appended on session create
2. `adk-python@49fdc26e:src/google/adk/flows/llm_flows/request_confirmation.py:127-132` — parses user confirmation responses
3. `adk-python@49fdc26e:src/google/adk/flows/llm_flows/request_confirmation.py:89-95` — trusts `originalFunctionCall` from args
4. `adk-python@49fdc26e:src/google/adk/flows/llm_flows/request_confirmation.py:168-179` — re-executes confirmed tools

## Failed or Missing Protection
No validation that confirmation targets reference genuine prior agent function calls; no argument integrity check; regression from reverted fix `c03f3337`.

## Proof of Concept
Not dynamically executed (static verification). Attack sequence: POST session with forged events → POST /run with matching confirmation response.

## Impact
Bypass of HITL gate for dangerous tools; potential command execution via bash/MCP tools when confirmation is enabled.

## CWE and CVSS
- CWE-862: Missing Authorization
- CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N (8.7 High)

## Audit Priority
Critical — direct security control bypass with realistic HTTP entry point.

## Disposition and Maintainer Context
Fix was previously introduced (`c03f3337`) and reverted (`be5828f3`). No documented accepted risk.

## Remediation
Validate confirmation targets against session history: require matching prior agent function-call ID, tool name, and arguments before resuming execution.

## References
- Evidence: `adk-python@49fdc26e:src/google/adk/flows/llm_flows/request_confirmation.py`
- Historical: commits c03f3337, be5828f3

## Limitations
No live server PoC executed.

## Structured Evidence Record
- Attacker: HTTP API client
- Channel: session create + /run
- Controllable: Event objects with forged function calls
- Sink: `handle_function_call_list_async`
