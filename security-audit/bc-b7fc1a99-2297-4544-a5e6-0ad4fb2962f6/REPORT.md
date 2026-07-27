# Security Audit Report

## 1. Repository, Target Revision, and Freshness

| Field | Value |
|-------|-------|
| Repository | https://github.com/forked-oss/adk-python |
| Audited revision | `49fdc26e40018a268da43803d555151dafe988b8` |
| Default branch | `main` |
| Target freshness | **fresh** |
| Audit run ID | `bc-b7fc1a99-2297-4544-a5e6-0ad4fb2962f6` |

## 2. Scope and Assumptions

**In scope:** `google-adk` Python package — `ApiServer`, `DevServer`, trigger routes, skill toolset, auth subsystem (outbound), CLI (`adk web`, `adk api_server`).

## 3. Repository Inventory

| Category | Details |
|----------|---------|
| Language | Python 3.10+ |
| Package manager | `uv` / `pyproject.toml` |
| HTTP | FastAPI + Uvicorn |
| CLI | `adk` entry point |
| CI | `continuous-integration.yml`, `release-publish.yml` |

## 4. Functional and Security Architecture

`ApiServer` exposes production endpoints without HTTP authentication. `_OriginCheckMiddleware` blocks cross-origin state-changing requests to loopback but is not a substitute for authentication. `DevServer` adds debug, eval, test runner, and file-write endpoints. Trigger routes accept unauthenticated PubSub/Eventarc POSTs.

## 5. Review Policy

- No `SECURITY.md`
- HITL confirmation forgery fixes in CHANGELOG (`c03f333`, `283e92e`)
- `dev_server.py` docstring warns dev endpoints should not be exposed in production

## 6. Threat Model

**Attacker:** Network client if bound beyond localhost; forged trigger payloads; dev server user.

## 7. Historical Security Evidence

| Fix | Status on HEAD |
|-----|----------------|
| User message cannot contain function calls | Present (`runners.py:1556`) |
| Confirmation target resolution | Present (`request_confirmation.py`) |
| YAML args key RCE block | Present (`config_agent_utils.py`) |
| Zip-slip in skills | Present (`_utils.py:196-204`) |

## 8. Campaigns and Coverage

| Campaign | Status |
|----------|--------|
| HTTP auth | complete |
| Trigger webhooks | complete |
| Dev endpoint exposure | complete |
| Dev test path traversal | complete |
| HITL bypass regression | complete (HTTP auth gap remains) |
| SAST | not run |

## 9. Tools and Static Analysis

Manual review primary.

## 10. Confirmed Findings

| ID | Severity | Title |
|----|----------|-------|
| [FIND-PY-001](findings/FIND-PY-001.md) | Critical | Production HTTP API lacks authentication |
| [FIND-PY-002](findings/FIND-PY-002.md) | High | Unauthenticated PubSub/Eventarc trigger endpoints |
| [FIND-PY-003](findings/FIND-PY-003.md) | High | DevServer exposes debug, eval, and test-runner endpoints via adk web |
| [FIND-PY-004](findings/FIND-PY-004.md) | Medium | Dev test GET/DELETE endpoints lack path traversal sanitization |
| [FIND-PY-005](findings/FIND-PY-005.md) | Medium | OpenAPI REST tool fetches arbitrary URLs without SSRF filtering |

**Counts:** Critical=1, High=2, Medium=2, Low=0, Informational=0

## 11. Unresolved Leads

| ID | Status |
|----|--------|
| LEAD-PY-001 | LocalEnvironment subprocess shell — unresolved (requires tool invocation) |
| LEAD-PY-002 | v0 pickle session storage — unresolved (legacy schema) |

Unresolved: **2**

## 12. Rejected Leads

- Missing audit logs — not a vulnerability per rejection rules
- Loopback default host — positive default; finding is missing auth when exposed

## 13. Exploit-Chain Analysis

FIND-PY-001 + FIND-PY-002: Forged trigger → agent run without credentials when triggers enabled and server network-reachable.

## 14. Overall Assessment

Python ADK defaults to loopback binding which reduces exposure, but the API has no authentication layer. Binding to `0.0.0.0` or deploying without IAP leaves full agent control plane open. HITL logic is sound at runner layer; HTTP authorization remains the primary gap.

## 15. Coverage Limitations

- No dynamic testing
- Dependency CVE scan not run
- GKE/Cloud Run deploy IAM not verified

## 16. Runtime Metadata

Worktree: `/opt/cursor/artifacts/security-audit/bc-b7fc1a99-2297-4544-a5e6-0ad4fb2962f6/worktrees/adk-python`
