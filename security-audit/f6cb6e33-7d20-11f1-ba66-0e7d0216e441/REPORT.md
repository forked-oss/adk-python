# Security Audit Report

## 1. Repository, Target Revision, and Freshness

| Field | Value |
|-------|-------|
| Repository | https://github.com/forked-oss/adk-python |
| Audited revision | `49fdc26e40018a268da43803d555151dafe988b8` |
| Target freshness | **fresh** |
| Audit run | `f6cb6e33-7d20-11f1-ba66-0e7d0216e441` |
| Audit date | 2026-07-26 |

## 2. Scope and Assumptions

**In scope:** `google.adk` package, `api_server`, `dev_server`, triggers, HITL confirmation flow, session/artifact APIs, tools, code executors.

**Assumptions:** API server may be deployed network-exposed; findings apply without reverse-proxy auth.

## 3. Repository Inventory

| Category | Details |
|----------|---------|
| Language | Python 3.10+ (~649 src modules) |
| Package | `google-adk` (Flit) |
| CLI | `adk` → `google.adk.cli:main` |
| HTTP | FastAPI + Uvicorn (`api_server.py`, `fast_api.py`, `dev_server.py`) |
| Triggers | PubSub, Eventarc (`trigger_routes.py`) |

## 4. Functional and Security Architecture

Production `api_server` exposes agent execution, session CRUD, artifacts, and webhooks without authentication. HITL confirmation flow in `request_confirmation.py` trusts `originalFunctionCall` from session events without integrity validation. Session creation accepts arbitrary `events[]` from API callers.

## 5. Review Policy

| Item | Status |
|------|--------|
| `SECURITY.md` | Not present |
| HITL fix `c03f3337` | **Reverted by `be5828f3`** — regression confirmed |
| Skill path traversal | Mitigated at `skill_toolset.py:685-688` |
| BashTool confirmation | Default requires confirmation (bypassable via F-01) |

## 6. Threat Model

**Attacker:** Unauthenticated network client; session history forger via API.

**Assets:** Agent tool execution (bash, MCP), session state, artifacts, v0 DB pickle data.

## 7. Historical Security Evidence

| Commit | Change | Status |
|--------|--------|--------|
| `c03f3337` | HITL confirmation forgery prevention | **Reverted** |
| `be5828f3` | Revert of above | **Present at HEAD** |
| `283e92e` | Reject user function calls | Present |
| `faa1744` | Block posix/nt in agent config | Present |

## 8. Campaigns and Coverage

| Campaign | Status |
|----------|--------|
| HITL confirmation bypass | complete — **critical regression** |
| HTTP auth enumeration | complete |
| Webhook triggers | complete |
| Session event injection | complete |
| Pickle deserialization | complete |
| SSRF (load_web_page) | complete — proxy gap |
| Debug/dev endpoints | complete |
| CodeQL/Semgrep | not-run |

## 9. Tools and Static Analysis

Manual review and git history mining. Semgrep/CodeQL unavailable.

## 10. Confirmed Findings

| ID | Severity | Title |
|----|----------|-------|
| FIND-PY-001 | Critical | HITL confirmation bypass regression (be5828f3 reverted c03f3337) |
| FIND-PY-002 | High | No authentication on production API server |
| FIND-PY-003 | High | Unauthenticated Pub/Sub and Eventarc triggers |
| FIND-PY-004 | Medium | Unsafe pickle deserialization in v0 session schema |
| FIND-PY-005 | Medium | Unauthenticated debug/dev endpoints |
| FIND-PY-006 | Medium | Proxy-mode SSRF gap in load_web_page |

## 11. Unresolved Leads

| Lead | Status |
|------|--------|
| Builder YAML upload (web mode) | Partially mitigated; auth gap remains |
| No SECURITY.md | Informational |

## 12. Rejected Leads

| Lead | Verdict |
|------|---------|
| Skill path traversal | Mitigated |
| Artifact path traversal | Mitigated (with noted partial rollback in CHANGELOG) |
| User function_call injection | Mitigated at `runners.py:1556` |

## 13. Exploit Chain Analysis

**Confirmed critical chain:** FIND-PY-002 → inject forged session events via `POST /sessions` → send forged HITL confirmation via `POST /run` → FIND-PY-001 re-executes arbitrary registered tools (e.g., `bash`) without human approval.

## 14. Overall Assessment

**6 confirmed findings (1 Critical, 2 High, 3 Medium).** Highest priority is the HITL confirmation bypass — a known fix (`c03f3337`) was reverted (`be5828f3`) and never re-applied. Combined with unauthenticated API and session event injection, this enables tool execution bypass.

## 15. Coverage Limitations

- Semgrep/CodeQL not run
- `./mvnw test` / full pytest suite not executed
- Slack integration and optional contrib modules reviewed at lower depth
- Cloud deployment IAM not audited

## 16. Runtime, Resource, and Cleanup Metadata

Worktree preserved. User checkout unmodified.
