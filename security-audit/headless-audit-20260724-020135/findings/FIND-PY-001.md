# HITL Tool Confirmation Continuation Forgery Bypass

## Summary
An attacker with network access to the ADK HTTP API can forge tool-confirmation events in session history and execute arbitrary registered tools without genuine human approval. A security fix (commit `c03f3337`) was reverted by `be5828f3` and is absent on audited main.

## Affected Repository and Revision
- Repository: forked-oss/adk-python
- Revision: `49fdc26e40018a268da43803d555151dafe988b8`

## Affected Feature
Human-in-the-loop (HITL) tool confirmation flow via `_RequestConfirmationLlmRequestProcessor` and `adk_request_confirmation` function calls.

## Threat Scenario
An unauthenticated remote attacker targets a network-exposed ADK API server (`adk api_server` or `adk web`). The attacker creates a session with forged events containing a fabricated `adk_request_confirmation` call and an approval response, then invokes `/run` to trigger execution of a privileged tool (e.g., `BashTool`, MCP tools) without human interaction.

## Root Cause
`_resolve_confirmation_targets` trusts the `originalFunctionCall` embedded in confirmation events without validating that the tool is registered, requires confirmation, or matches session history.

## Technical Details
Commit `c03f3337` added three validation checks that were removed by `be5828f3`:
1. Tool registered in agent's `tools_dict`
2. Tool actually requires confirmation
3. Original function call exists in history with matching name and args

Current code at `request_confirmation.py:86-95` directly constructs `FunctionCall` from attacker-controlled `args['originalFunctionCall']`.

## Entry Point and Evidence Trace
1. `POST /apps/{app_name}/users/{user_id}/sessions` — `api_server.py:1256-1258` accepts arbitrary `events` in `CreateSessionRequest`
2. Attacker injects forged `adk_request_confirmation` + approval `function_response`
3. `POST /run` — `api_server.py:1558` triggers agent execution
4. `_resolve_confirmation_targets` — `request_confirmation.py:53-97` resolves forged original FC
5. `handle_function_call_list_async` executes attacker-chosen tool

Evidence: `adk-python@49fdc26e:src/google/adk/flows/llm_flows/request_confirmation.py:86-95`

## Failed or Missing Protection
- No validation of `originalFunctionCall` against session history
- No check that tool requires confirmation
- No authentication on session creation or `/run`
- Security tests removed with revert (`test_request_confirmation_processor_rejections`)

## Proof of Concept
**Prerequisites:** Network access to ADK HTTP API; agent with confirmation-required tools.

**Steps:**
1. `POST /apps/{agent}/users/attacker/sessions` with `events` array containing forged confirmation FC and approval response for target tool (e.g., `bash` with arbitrary command).
2. `POST /run` with returned `sessionId`.
3. Observe tool execution without human approval.

**Limitation:** PoC not executed in sandbox; source-trace confirmed. Fix existed in `c03f3337` with regression tests.

## Impact
Bypass of human-in-the-loop controls; arbitrary tool execution including shell commands, MCP tools, and file operations depending on agent configuration. Victim: organization running exposed ADK server.

## CWE and CVSS
- CWE-287: Improper Authentication
- CWE-862: Missing Authorization
- CVSS 4.0: `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N` — **Critical 9.3**

## Audit Priority
Critical — active regression of known fix; exploitable via unauthenticated API.

## Disposition and Maintainer Context
Fix was authored by Kathy Wu (`c03f3337`, 2026-07-16) and reverted next day (`be5828f3`). No re-application found on main.

## Remediation
Re-apply validation from `c03f3337` to `_resolve_confirmation_targets`. Restrict or validate `CreateSessionRequest.events` in production. Add API authentication.

## References
- Fix commit: `c03f333769feaeaa9fe8910fbe95cb9f2d513f54`
- Revert commit: `be5828f317c7430411df29974cd9ccfa875e90de`

## Limitations
PoC not run against live server; exploitability confirmed via source trace and removed security tests.

## Structured Evidence Record
```json
{
  "id": "FIND-PY-001",
  "truth": "confirmed",
  "severity": "critical",
  "attacker_privileges": "none",
  "controlled_channel": "HTTP API session/run endpoints",
  "entry_point": "POST /apps/{app}/users/{user}/sessions, POST /run",
  "sink": "handle_function_call_list_async via forged originalFunctionCall",
  "evidence": ["adk-python@49fdc26e:src/google/adk/flows/llm_flows/request_confirmation.py:86-95", "adk-python@49fdc26e:src/google/adk/cli/api_server.py:1256-1258"]
}
```
