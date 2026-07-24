# Security Audit Report

## 1. Repository, Target Revision, and Freshness
- **Repository:** https://github.com/forked-oss/adk-python
- **Audited revision:** `49fdc26e40018a268da43803d555151dafe988b8`
- **Branch:** `origin/main`
- **Freshness:** fresh (fetched 2026-07-24T02:01Z)
- **Checkout path:** `/agent/repos/adk-python` (preserved; audit in isolated worktree)

## 2. Scope and Assumptions
- **Scope:** Shipped Python library and CLI servers (`api_server`, `dev_server`, `fast_api`, tools, flows, triggers).
- **Assumptions:** ADK servers may be deployed network-exposed (Cloud Run, Docker, LAN). Infrastructure IAM is compensating control but not verified in code.
- **Exclusions:** Third-party dependency CVEs without verified call paths; test-only fixtures.

## 3. Repository Inventory
| Category | Details |
|----------|---------|
| Languages | Python 3.10+ |
| Package | `pyproject.toml`, `uv.lock` |
| Entry points | `adk` CLI, FastAPI servers |
| HTTP servers | `ApiServer` (prod), `DevServer` (dev) |
| Services | Session, artifact, memory, trigger routes |
| Tools | BashTool, MCP, skills, load_web_page, code executors |
| CI | `.github/workflows/` |
| Tests | `tests/`, `tests/integration/` |

## 4. Functional and Security Architecture
ADK Python is an agent development framework. HTTP API exposes agent execution (`/run`), session/artifact CRUD, optional PubSub/Eventarc triggers, and dev-only builder/debug endpoints. HITL tool confirmation uses `adk_request_confirmation` function calls processed by `_RequestConfirmationLlmRequestProcessor`. No application-level authentication exists; origin-check middleware provides CSRF protection for browser cross-origin requests only.

## 5. Review Policy
- Dev server endpoints explicitly marked "should NOT be exposed in production" (`dev_server.py:205-208`).
- `UnsafeLocalCodeExecutor` documented as dangerous.
- BashTool requires confirmation by default but bypassable (FIND-PY-001).
- Origin-check middleware does not apply to server-to-server requests without Origin header.

## 6. Threat Model
| Element | Description |
|---------|-------------|
| Assets | LLM credentials, session data, agent configs, host filesystem via tools |
| Attackers | Unauthenticated network clients, malicious session event injectors |
| Entry points | HTTP API (`/run`, sessions, triggers), CLI (local) |
| Trust boundaries | HTTP client → API server → agent tools → host |
| Dangerous ops | BashTool, skill scripts, MCP, builder file write (dev) |

## 7. Historical Security Evidence
- **c03f3337** (2026-07-16): Fixed tool confirmation continuation forgery with validation and tests.
- **be5828f3** (2026-07-17): Reverted fix — current main vulnerable.
- Pattern: HITL bypass via event injection; fix existed but not propagated.

## 8. Campaigns and Coverage
| Campaign | Status | Coverage |
|----------|--------|----------|
| HTTP API auth enumeration | complete | All routes in api_server.py, dev_server.py |
| HITL confirmation flow | complete | request_confirmation.py traced; git history verified |
| Webhook triggers | complete | trigger_routes.py |
| Path traversal (builder/skills) | complete | Protected |
| SSRF (load_web_page) | complete | Protected with IP pinning |
| Command execution sinks | complete | BashTool, skill_toolset, dev test runner |
| Anti-anchoring fresh review | complete | Independent enumeration confirmed |

## 9. Tools and Static Analysis
| Tool | Status |
|------|--------|
| Semgrep | not installed |
| CodeQL | not installed |
| Manual source review | complete |
| Git history mining | complete |

## 10. Confirmed Findings
| ID | Severity | Title |
|----|----------|-------|
| FIND-PY-001 | Critical | HITL tool confirmation continuation forgery bypass |
| FIND-PY-002 | High | Unauthenticated agent execution and session API |
| FIND-PY-003 | High | Unauthenticated PubSub/Eventarc trigger endpoints |

## 11. Unresolved and Low-Priority Leads
- OAuth token endpoint SSRF (config-driven, indirect): unresolved, low priority
- Static file `follow_symlink=True` on `/dev-ui/`: low, requires symlink in assets tree

## 12. Rejected and Duplicate Leads
- Builder path traversal: rejected — `_resolve_under_dir` containment verified
- Skill zip slip: rejected — entry name validation in `_utils.py:196-204`
- load_web_page SSRF: rejected — IP pinning and no-redirect policy verified

## 13. Exploit-Chain Analysis
FIND-PY-001 + FIND-PY-002 chain: unauthenticated API enables session event injection → HITL bypass → arbitrary tool execution (e.g., BashTool). Chain confirmed via source trace; not separately PoC'd.

## 14. Overall Assessment
**1 Critical, 2 High confirmed findings.** The HITL bypass is an active regression of a known fix. Unauthenticated API and triggers create broad attack surface when servers are network-exposed without infrastructure auth.

## 15. Coverage Limitations
- Semgrep/CodeQL not available on host
- No dynamic PoC execution against live server
- Dependency CVE reachability not exhaustively verified
- Cloud deployment IAM configurations not audited

## 16. Runtime, Resource, and Cleanup Metadata
- Run ID: `headless-audit-20260724-020135`
- Worktree: `/tmp/audit-output/headless-audit-20260724-020135/worktrees/adk-python`
- Host: 8 CPU, 47Gi RAM
- User checkout preserved unchanged
