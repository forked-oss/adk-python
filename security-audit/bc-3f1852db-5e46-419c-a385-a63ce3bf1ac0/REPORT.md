# Security Audit Report

## 1. Repository, Target Revision, and Freshness
- Repository: https://github.com/forked-oss/adk-python
- Audited revision: 49fdc26e40018a268da43803d555151dafe988b8 (49fdc26e)
- Target freshness: fresh (HEAD matches `origin/main`)
- Run ID: bc-3f1852db-5e46-419c-a385-a63ce3bf1ac0

## 2. Scope and Assumptions
Headless audit of ADK Python SDK. `ApiServer` and `DevServer` are HTTP surfaces. Default bind `127.0.0.1` but `--host 0.0.0.0` supported.

## 3. Repository Inventory
- **Language:** Python 3.10+
- **Package:** `google-adk` via uv/pip
- **HTTP:** FastAPI `ApiServer`, `DevServer`, `get_fast_api_app()` builder
- **CLI:** `adk web`, `adk api_server`, `adk run`, deploy
- **Tools:** BashTool, SkillToolset, MCP, OpenAPI tools
- **Session:** in-memory, database (SQLAlchemy), Vertex

## 4. Functional and Security Architecture
FastAPI with `_OriginCheckMiddleware` (bypassed when no Origin header). No Bearer/JWT auth. Triggers accept PubSub/Eventarc without signature verification. `state_delta` passed to runner. v0 DB schema uses pickle deserialization.

## 5. Review Policy
`ExecuteBashTool` defaults to `allowed_command_prefixes=("*",)`. Dev server adds `/dev/*` routes including builder file write. No SECURITY.md for API auth.

## 6. Threat Model
- **Assets:** agents, sessions, artifacts, memory, host via bash/skills/MCP
- **Attackers:** network clients (especially without Origin header)
- **Entry points:** `/run`, `/run_sse`, `/run_live`, sessions, triggers, `/dev/*`, A2A

## 7. Historical Security Evidence
- Tool confirmation hardening (c03f3337 referenced in prior audits)
- OAuth SSRF fixes
- Load web page SSRF mitigations with IP pinning

## 8. Campaigns and Coverage
| Campaign | Status |
|----------|--------|
| HTTP/API authentication | complete |
| State injection | complete |
| Trigger authentication | complete |
| Origin middleware bypass | complete |
| Skill path traversal | complete (mitigated) |
| Pickle deserialization | partial (v0 schema noted as lead) |
| Dev server surfaces | complete |
| CodeQL/Semgrep | not run |
| Anti-anchoring | complete |

## 9. Tools and Static Analysis
CodeQL/Semgrep not installed.

## 10. Confirmed Findings
- [High] FIND-PY-001: Unauthenticated ApiServer exposes agent execution and session APIs
- [High] FIND-PY-002: Cross-session state injection via HTTP state_delta
- [High] FIND-PY-003: Unauthenticated Pub/Sub and Eventarc trigger endpoints

Counts: Critical=0, High=3, Medium=0, Low=0, Informational=0

## 11. Unresolved and Low-Priority Leads
- Origin middleware bypass when Origin header absent (`api_server.py:318-321`)
- Pickle deserialization in v0 session schema (DB compromise prerequisite)
- BashTool default allow-all commands
- StaticFiles `follow_symlink=True`
- Dev server builder file write (`/dev/apps/*/builder/save`)

## 12. Rejected and Duplicate Leads
- Skill zip path traversal: blocked in `_utils.py`
- Load web page SSRF: IP pinning present (proxy bypass noted as lead)

## 13. Exploit-Chain Analysis
Missing auth + state injection + unauthenticated triggers form exploitable chain. No PoC executed.

## 14. Overall Assessment
Three confirmed high findings. Strongest trigger surface among SDKs (explicit PubSub/Eventarc routes). Do not expose without perimeter auth.

## 15. Coverage Limitations
No dependency scan, no dynamic PoC, pickle lead not elevated to confirmed (requires DB compromise).

## 16. Runtime, Resource, and Cleanup Metadata
- Output: `/tmp/audit-20260729T020126Z-6de27f8a/`
- Worktree: detached at 49fdc26e
- User checkout: unchanged
