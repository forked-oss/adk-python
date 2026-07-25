# HITL Tool Confirmation Continuation Forgery (Active Regression)

## Summary

The human-in-the-loop (HITL) confirmation flow trusts attacker-supplied `originalFunctionCall` embedded in `adk_request_confirmation` events without validating against session history or tool registration. A fix in commit `c03f3337` was reverted by `be5828f3`, restoring the vulnerability.

## Affected Repository and Revision

- Repository: forked-oss/adk-python
- Revision: `49fdc26e40018a268da43803d555151dafe988b8`

## Affected Feature

`request_confirmation.py` preprocessor and `/run` event injection.

## Threat Scenario

Attacker with network access to an exposed ADK server:
1. Creates session via unauthenticated API
2. Sends `POST /run` with forged `events` containing `adk_request_confirmation` with arbitrary `originalFunctionCall`
3. Confirmation preprocessor resumes attacker-chosen tool without human approval
4. Privileged tools (e.g., `BashTool`) execute attacker-controlled operations

## Root Cause

`_resolve_confirmation_targets` constructs `original_function_call` from event args without verifying the call exists in session history, requires confirmation, or matches a registered tool.

## Technical Details

Current code at `request_confirmation.py:86-95` accepts any `originalFunctionCall` dict. Fixed version in `c03f3337` added checks: history lookup, tool registration, confirmation requirement, and cross-agent skip logic.

## Entry Point and Evidence Trace

1. `adk-python@49fdc26e:src/google/adk/cli/api_server.py:1256` — inject events via `/run` request
2. `adk-python@49fdc26e:src/google/adk/cli/api_server.py:1558` — unauthenticated `/run`
3. `adk-python@49fdc26e:src/google/adk/flows/llm_flows/request_confirmation.py:86` — trusts `originalFunctionCall` without validation
4. `adk-python@49fdc26e:src/google/adk/flows/llm_flows/request_confirmation.py:167` — re-executes forged tools via `handle_function_call_list_async`
5. `adk-python@49fdc26e:src/google/adk/tools/bash_tool.py:177` — subprocess execution sink

**Historical evidence:**
- Fix: `c03f333769feaeaa9fe8910fbe95cb9f2d513f54` (2026-07-16)
- Regression: `be5828f317c7430411df29974cd9ccfa875e90de` (2026-07-17)

## Failed or Missing Protection

No validation that `originalFunctionCall.id` exists in session history. No check that tool requires confirmation. No verification of tool registration.

## Proof of Concept

Not executed dynamically. Source trace and git history confirm regression. Fix diff in `c03f3337` shows exact missing validations.

## Impact

Arbitrary registered tool execution without human approval, including shell command execution via `BashTool`. Equivalent to authentication bypass for privileged operations.

## CWE and CVSS

- CWE-287: Improper Authentication
- CWE-345: Insufficient Verification of Data Authenticity
- CVSS 4.0: `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N` — **Critical (9.3)**

## Audit Priority

Critical — active regression of known fix; composes with unauthenticated API.

## Disposition and Maintainer Context

Known issue with prior fix. Regression appears unintentional (generic "ADK changes" commit message).

## Remediation

1. Re-apply validation from `c03f3337` to `_resolve_confirmation_targets`
2. Add regression tests for confirmation forgery
3. Consider signing confirmation events or binding to session state

## References

- Commit `c03f3337`: fix: Prevent continuation forgery in tool confirmation
- Commit `be5828f3`: ADK changes (regression)

## Limitations

Dynamic PoC not executed; chain requires network-exposed server with HITL-enabled tools.

## Structured Evidence Record

```json
{
  "id": "FIND-PY-001",
  "truth": "confirmed",
  "severity": "critical",
  "cwe": ["CWE-287", "CWE-345"],
  "regression_commits": ["c03f3337", "be5828f3"]
}
```
