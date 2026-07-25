# Security Audit Report

## 1. Repository, Target Revision, and Freshness

| Field | Value |
|-------|-------|
| Repository | https://github.com/forked-oss/adk-python |
| Audited revision | `49fdc26e40018a268da43803d555151dafe988b8` |
| Target freshness | **fresh** |
| Audit run ID | `f6cb6e33-7d20-11f1-ba66-0e7d0216e441` |

## 2. Scope and Assumptions

Audited `src/google/adk/` production code including `ApiServer`, `DevServer`, triggers, tools, and flows. Assumes network-exposed deployment without external auth proxy.

## 3. Repository Inventory

| Category | Details |
|----------|---------|
| Language | Python 3.10+ |
| Package | `google-adk` (FastAPI, uvicorn, httpx) |
| HTTP | `ApiServer`, optional `DevServer`, trigger routes |
| Auth | Tool OAuth only; **no API server auth** |
| Tests | ~585 test files |

## 4. Functional and Security Architecture

ADK Python provides agent orchestration via FastAPI. HITL confirmation flow processes user-authored events containing `adk_request_confirmation` responses. Session events can be injected via `/run` request body. Trigger endpoints lack application-layer token verification.

## 5. Review Policy

No `SECURITY.md`. `dev_server.py` documents dev endpoints should not be exposed in production. `UnsafeLocalCodeExecutor` documented as unsafe.

## 6. Threat Model

Unauthenticated `/run` + forged confirmation events → bypass HITL → execute privileged tools (e.g., `BashTool`).

## 7. Historical Security Evidence

| Commit | Pattern |
|--------|---------|
| `c03f3337` | HITL confirmation forgery fix — validates `originalFunctionCall` against history |
| `be5828f3` | **Regression** — reverted `c03f3337`; current main vulnerable |
| `74f235b1` | YAML RCE via nested `args` — denylist in web mode |
| `0c4f1570` | Trigger `user_id` path injection fix |

## 8. Campaigns and Coverage

| Campaign | Status |
|----------|--------|
| HITL confirmation bypass | complete — **vulnerable (regression)** |
| API auth | complete — missing |
| Trigger auth | complete — missing |
| Path traversal (builder/skills) | complete — mitigated |
| SSRF (load_web_page) | complete — mitigated |
| Pickle deserialization | partial — Spanner/MySQL dialect only |
| CodeQL/Semgrep | not-run |

## 9. Tools and Static Analysis

Manual review and git history. CodeQL/Semgrep unavailable.

## 10. Confirmed Findings

| ID | Severity | Title |
|----|----------|-------|
| FIND-PY-001 | Critical | HITL tool confirmation continuation forgery (active regression) |
| FIND-PY-002 | High | Unauthenticated agent execution API |
| FIND-PY-003 | High | Unauthenticated webhook triggers |
| FIND-PY-004 | Medium | BashTool allows all commands by default |

## 11. Unresolved Leads

| ID | Claim |
|----|-------|
| LEAD-PY-001 | Pickle deserialization in session storage |
| LEAD-PY-002 | YAML args denylist not enforced outside web mode |
| LEAD-PY-003 | Origin middleware bypass for server-to-server requests |

## 12. Rejected Leads

| Lead | Reason |
|------|--------|
| Builder path traversal | `is_relative_to` checks in `fast_api.py` |
| Skill zip-slip | Checks in `skills/_utils.py` |
| `yaml.load` unsafe | Only `yaml.safe_load` used |

## 13. Exploit-Chain Analysis

FIND-PY-002 + FIND-PY-001 + FIND-PY-004: Unauthenticated `/run` → inject forged confirmation event → bypass HITL → `BashTool` executes arbitrary shell commands. **Confirmed chain.**

## 14. Overall Assessment

**1 Critical, 2 High, 1 Medium confirmed.** The HITL regression (`be5828f3` reverting `c03f3337`) is the highest-priority issue, enabling tool execution bypass on network-exposed servers.

## 15. Coverage Limitations

- No dynamic PoC executed
- Dependency CVEs not assessed
- CodeQL/Semgrep unavailable

## 16. Runtime Metadata

Worktree: `/tmp/audit-output/f6cb6e33-7d20-11f1-ba66-0e7d0216e441/repos/adk-python/worktree`
