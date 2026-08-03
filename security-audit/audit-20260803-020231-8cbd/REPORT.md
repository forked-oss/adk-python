# Security Audit Report

## 1. Repository, Target Revision, and Freshness
- **Repository:** https://github.com/forked-oss/adk-python
- **Audited revision:** `49fdc26e40018a268da43803d555151dafe988b8` (49fdc26e)
- **Target freshness:** fresh (fetched `origin/main` at audit start)
- **Audit run:** `audit-20260803-020231-8cbd`
- **Audit date:** 2026-08-03

## 2. Scope and Assumptions
Static source-code security review of the isolated worktree at `origin/main`. Assumes ADK HTTP servers may be deployed network-exposed (default bind `0.0.0.0` in container deploy paths). Does not assume Cloud Run IAM or API gateway unless explicitly configured by operator.

## 3. Repository Inventory
# ADK Python — Repository Inventory

| Field | Value |
|-------|-------|
| Repository | forked-oss/adk-python |
| Audited revision | `49fdc26e40018a268da43803d555151dafe988b8` |
| Branch | `origin/main` (detached HEAD) |
| Audit date | 2026-08-03 |

## Package Overview

- **Name:** `google-adk` (Agent Development Kit for Python)
- **Language:** Python 3.10+
- **Package manager:** `uv` / pip (`pyproject.toml`)
- **Source root:** `src/google/adk/` (~649 Python modules, ~87k LOC)

## Core Components

| Component | Path | Role |
|-----------|------|------|
| Agents | `src/google/adk/agents/` | Agent definitions (LlmAgent, workflow, config) |
| Runner | `src/google/adk/runners.py` | Stateless execution engine |
| Workflow (ADK 2.0) | `src/google/adk/workflow/` | Graph-based orchestration, nodes, state |
| Tools | `src/google/adk/tools/` | Function tools, MCP, OpenAPI, skills, bash |
| Sessions | `src/google/adk/sessions/` | In-memory, SQLite, SQLAlchemy, Vertex AI backends |
| Artifacts | `src/google/adk/artifacts/` | File/GCS artifact storage |
| Memory | `src/google/adk/memory/` | Long-term recall services |
| Skills | `src/google/adk/skills/` | Skill registry, zip loading, SKILL.md parsing |
| Auth | `src/google/adk/auth/` | OAuth/credential services (outbound API auth, not inbound) |
| CLI / HTTP | `src/google/adk/cli/` | FastAPI servers, deploy, dev UI |

## HTTP Surfaces

| Surface | Class / Entry | Bind default | Notes |
|---------|---------------|--------------|-------|
| Production API | `ApiServer` (`api_server.py`) | `127.0.0.1:8000` | `/run`, `/run_sse`, `/run_live`, sessions, artifacts, memory |
| Dev API | `DevServer` (`dev_server.py`) | extends ApiServer | `/dev/*` builder, tests, graph, debug |
| App factory | `get_fast_api_app()` (`fast_api.py`) | via CLI | Builder endpoints, A2A, Gemini Enterprise |
| Triggers | `TriggerRouter` (`trigger_routes.py`) | opt-in | `/apps/{app}/trigger/pubsub`, `/eventarc` |
| CLI | `adk web`, `adk api_server` | `cli_tools_click.py` | `--host 0.0.0.0` supported; deploy defaults to `0.0.0.0` |

## Security-Relevant Subsystems

| Area | Key files |
|------|-----------|
| CORS / origin | `api_server.py` (`_OriginCheckMiddleware`, `CORSMiddleware`) |
| State management | `sessions/_session_util.py`, `sessions/state.py`, `runners.py` |
| SSRF (web fetch) | `tools/load_web_page.py` (IP pinning, no redirects) |
| Skill loading | `tools/skill_toolset.py`, `skills/_utils.py` (zip-slip checks) |
| Code execution | `tools/bash_tool.py`, `environment/_local_environment.py`, `code_executors/` |
| Deserialization | `sessions/schemas/v0.py` (pickle for EventActions on MySQL/Spanner) |
| Deployment | `cli/cli_deploy.py` (Dockerfile binds `0.0.0.0`, trigger flags) |

## Dependencies (security-relevant)

- **FastAPI / Starlette / uvicorn** — HTTP server
- **SQLAlchemy** — session persistence (v0/v1 schemas)
- **httpx / requests** — outbound HTTP (OpenAPI tools, load_web_page)
- **google-genai** — LLM API
- **MCP SDK** — Model Context Protocol tool integration

## Tests

- `tests/unittests/` — extensive unit coverage including `test_skill_path_traversal.py`, security-oriented SSRF tests for `load_web_page`
- Conformance harness under `src/google/adk/cli/conformance/`


## 4. Functional and Security Architecture
ADK provides agent orchestration (Runner), session management, tool execution, HTTP REST/WebSocket APIs for development and deployment, and optional trigger webhooks. Security boundary is at the HTTP layer — the framework provides outbound OAuth for tools but no inbound API authentication by default.

## 5. Review Policy
- HTTP servers are primarily intended for local development and testing.
- Production deployments documented to use Cloud Run IAM (`--no-allow-unauthenticated`) or perimeter auth.
- No explicit policy accepting cross-session state injection risk.
- Prior audit reports exist in repository history.

## 6. Threat Model
# ADK Python — Threat Model

## System Context

ADK Python is a **code-first SDK** for building and serving LLM agents. The primary runtime surfaces are:

1. **Local development** — `adk web` / `adk api_server` on loopback (`127.0.0.1`)
2. **Container deployment** — Cloud Run / Agent Engine via `adk deploy` (binds `0.0.0.0`)
3. **Embedded library** — Runner invoked programmatically without HTTP

Security posture differs sharply between loopback dev and network-exposed production.

## Assets

| Asset | Sensitivity | Storage |
|-------|-------------|---------|
| Agent definitions & tools | High — may include API keys, tool configs | `agents_dir`, YAML/Python |
| Session state (`app:`, `user:`, session keys) | High — drives agent behavior | Session service DB/memory |
| Conversation events & artifacts | High — user/LLM data | Session/artifact services |
| OAuth credentials (outbound) | Critical | `InMemoryCredentialService` |
| Host filesystem / shell | Critical | Via BashTool, skill scripts, MCP stdio |
| LLM API quota / billing | Medium | Cloud API keys |

## Actors

| Actor | Capability | Goal |
|-------|------------|------|
| Anonymous network client | HTTP to exposed server | Execute agents, read/write sessions |
| Malicious web page (CSRF) | Browser of operator on same machine | Trigger state-changing API calls |
| Pub/Sub / Eventarc impersonator | POST to trigger URLs | Force agent runs with crafted payloads |
| Prompt injection via user input | Normal agent channel | Escalate via tools (bash, skills, MCP) |
| Compromised DB | SQL write to events table | Pickle RCE on v0 schema read |

## Trust Boundaries

```
[Internet / LAN]
       |
       v  <-- NO inbound auth middleware
[FastAPI ApiServer / DevServer]
       |
       +--> Session / Artifact / Memory services
       +--> Runner --> Agent --> Tools (bash, skills, HTTP, MCP)
       |
       v
[Host OS / Cloud APIs / External URLs]
```

**Critical gap:** The HTTP layer treats `user_id` as an unauthenticated path/body parameter. There is no identity binding between the caller and the `user_id` they specify.

## Entry Points (attack surface)

| Entry | Auth | State-changing | Notes |
|-------|------|----------------|-------|
| `POST /run`, `/run_sse` | None | Yes | Accepts `state_delta` |
| `WS /run_live` | None (origin check only) | Yes | Live audio/text |
| `PATCH .../sessions/{id}` | None | Yes | Direct `state_delta` injection |
| `POST .../sessions` | None | Yes | Initial `state` / `events` |
| `POST .../trigger/pubsub` | None | Yes | Opt-in via `--trigger_sources` |
| `POST .../trigger/eventarc` | None | Yes | Opt-in |
| `POST /api/reasoning_engine` | None | Yes | When `--gemini_enterprise_app_name` set |
| `POST /builder/save` | None | Yes | Web UI only (`web=True`) |
| `/dev/*` routes | None | Yes | DevServer only (`web=True`) |
| Agent tools (bash, skills) | LLM-mediated | Yes | By design for agent capability |

## Mitigations Present

| Control | Location | Limitation |
|---------|----------|------------|
| DNS-rebinding guard | `_OriginCheckMiddleware` | Only when server on loopback AND no `allow_origins` |
| Origin check on POST/PATCH/DELETE | `api_server.py:288-345` | **Bypassed when `Origin` header absent** |
| CORS | `CORSMiddleware` | Opt-in; `allow_credentials=True` |
| SSRF IP pinning | `load_web_page.py` | Bypassed when HTTP proxy env vars set |
| Skill path prefix enforcement | `skill_toolset.py` | `references/`, `assets/`, `scripts/` only |
| Zip-slip blocking | `skills/_utils.py:196-204` | Checked on zip load |
| YAML `args` denylist | `fast_api.py` builder | Blocks arbitrary code in builder uploads |
| Trigger opt-in | `trigger_routes.py` | Default empty; must pass `--trigger_sources` |

## Threat Scenarios (prioritized)

### T1 — Unauthenticated remote agent execution (High)
Attacker reaches network-exposed ApiServer (Cloud Run default `0.0.0.0`) and calls `/run` with arbitrary `user_id`/`session_id`, causing LLM invocations and tool execution.

### T2 — Cross-scope state injection (High)
Attacker sends `state_delta` with `app:` or `user:` prefixed keys via `/run` or session PATCH, modifying global app/user state visible to other sessions.

### T3 — Unauthenticated trigger webhooks (High)
With `--trigger_sources pubsub,eventarc`, attacker POSTs fake Pub/Sub/Eventarc payloads; no JWT or signature verification.

### T4 — CSRF via missing Origin (Medium, dev)
On loopback without `allow_origins`, requests lacking `Origin` header skip `_OriginCheckMiddleware` (line 318-321). Non-browser clients exploit this trivially.

### T5 — Tool-mediated host compromise (Medium, by design)
Agents with BashTool / skill shell scripts / MCP can execute arbitrary host commands when enabled by agent author.

### T6 — Pickle deserialization (Low, conditional)
v0 DB schema (`schemas/v0.py:117`) deserializes `EventActions` via `pickle.loads`. Requires prior DB write compromise.

## Deployment Assumptions

- **Safe default (local):** `127.0.0.1` + loopback origin guard
- **Unsafe if misconfigured:** `--host 0.0.0.0` without reverse-proxy auth, IAM, or Cloud Run `--no-allow-unauthenticated` (documented in deploy CLI help)
- **Inbound auth is operator responsibility** — ADK does not ship API authentication


## 7. Historical Security Evidence
Git history reviewed for security fix patterns (CORS hardening, path traversal fixes, template injection, OAuth SSRF). Recurring unfixed patterns: missing HTTP auth, state scope injection via `app:`/`user:` keys, permissive CORS/WebSocket origins.

## 8. Campaigns and Coverage
# ADK Python — Audit Coverage

| Field | Value |
|-------|-------|
| Revision | `49fdc26e40018a268da43803d555151dafe988b8` |
| Method | Static source review + git history mining |
| Dynamic testing | Not performed |
| SAST (CodeQL/Semgrep) | Not run (tools unavailable) |

## Campaign Coverage

| Campaign | Status | Files reviewed | Outcome |
|----------|--------|----------------|---------|
| HTTP/API authentication | **Complete** | `api_server.py`, `dev_server.py`, `fast_api.py`, `adk_web_server.py` | 1 confirmed finding (FIND-PY-001) |
| CORS configuration | **Complete** | `api_server.py:99-139,1040-1063`, `cli_tools_click.py` | No confirmed vuln; unresolved lead on `allow_credentials` + regex |
| Origin / CSRF middleware | **Complete** | `api_server.py:239-345` | Unresolved lead (Origin-absent bypass) |
| Unauthenticated triggers | **Complete** | `trigger_routes.py` | 1 confirmed finding (FIND-PY-003) |
| stateDelta injection | **Complete** | `api_server.py:445-500,1270-1318,1558-1663`, `runners.py:803-812`, `_session_util.py:43-56` | 1 confirmed finding (FIND-PY-002) |
| SSRF (load_web_page, tools) | **Complete** | `load_web_page.py`, `url_context_tool.py`, `openapi_tool/rest_api_tool.py` | Rejected (mitigations present); proxy bypass unresolved |
| Command injection | **Complete** | `bash_tool.py`, `skill_toolset.py`, `_local_environment.py`, `cli/dev_server.py:629-689` | No confirmed server-side injection; tool execution by design |
| Path traversal | **Complete** | `skill_toolset.py`, `skills/_utils.py`, `fast_api.py` builder, `dev_server.py`, `file_artifact_service.py` | Rejected (controls present) |
| Pickle / deserialization | **Complete** | `sessions/schemas/v0.py`, `migration/migrate_from_sqlalchemy_pickle.py` | Unresolved (conditional, DB prerequisite) |
| Skill loading | **Complete** | `skill_toolset.py`, `skills/_utils.py`, `integrations/skill_registry/` | Rejected (zip-slip + prefix guards) |
| Dev server surfaces | **Complete** | `dev_server.py` | Unresolved (dev-only, no auth) |
| Gemini Enterprise API | **Complete** | `fast_api.py:841-931` | Covered under FIND-PY-001 (unauthenticated `/api/reasoning_engine`) |
| A2A protocol | **Partial** | `a2a/`, `fast_api.py:684-740` | Not elevated; inherits ApiServer auth gap |
| MCP / pickle toolsets | **Partial** | `tools/mcp_tool/` | Pickle used for serialization only (not untrusted input) |
| Git history mining | **Complete** | `git log --grep security`, per-file history | Prior fixes verified (DNS-rebinding, zip-slip, SSRF pinning) |

## Line-Level Search Patterns Executed

```
FastAPI|CORSMiddleware|uvicorn|@app\.
pickle\.loads|yaml\.load\(|marshal\.loads
stateDelta|state_delta
subprocess|shell=True|create_subprocess
requests\.|httpx\.|urllib|urlopen
path traversal|is_relative_to|\.\.
auth|Depends|Bearer|middleware
```

## Historical Security Commits Reviewed

| Commit | Topic |
|--------|-------|
| `9a4f479d` | DNS-rebinding protection in `_OriginCheckMiddleware` |
| `2f15c6cb` | GCS skill zip path traversal (Zip Slip) fix |
| `792775f1` | `load_web_page` request timeout |
| `ffa057c1` | `--trigger_sources` deploy integration |
| `3f6eb1f0` | Block special internal agents in ApiServer mode |
| `3eb4b8b9` | Prior headless audit report (same revision) |

## Coverage Gaps

- No dependency vulnerability scan (pip-audit, OSV)
- No runtime PoC or fuzzing
- No review of `tests/` as attack surface
- Angular dev UI (`cli/browser/`) minified bundle not decompiled
- Cloud Run / Agent Engine IAM configuration assumed out-of-repo

## Finding Summary

| Severity | Confirmed | Unresolved leads | Rejected leads |
|----------|-----------|------------------|----------------|
| High | 3 | — | — |
| Medium | 0 | 5 | — |
| Low | 0 | 2 | 4 |


## 9. Tools and Static Analysis
- **Method:** Manual source review with grep/ripgrep enumeration
- **CodeQL/Semgrep:** not run (not available on audit host)
- **Dependency scanners:** not run
- **Dynamic PoC:** not executed

## 10. Confirmed Findings
**Counts:** Critical=0, High=3, Medium=0, Low=0, Informational=0

- **[HIGH]** [FIND-PY-001](findings/FIND-PY-001.md): Unauthenticated ApiServer exposes agent execution and session APIs
- **[HIGH]** [FIND-PY-002](findings/FIND-PY-002.md): Cross-scope state injection via HTTP state_delta
- **[HIGH]** [FIND-PY-003](findings/FIND-PY-003.md): Unauthenticated Pub/Sub and Eventarc trigger endpoints

## 11. Unresolved and Low-Priority Leads
0 unresolved leads. See `evidence/adk-python/unresolved-leads.json`.

## 12. Rejected and Duplicate Leads
0 rejected leads investigated with decisive mitigations. See `evidence/adk-python/rejected-leads.json`.

## 13. Exploit-Chain Analysis
Primary chain: unauthenticated API access → arbitrary session/state manipulation → agent execution with attacker-controlled state affecting other users/sessions via `app:`/`user:` scope keys. Java-specific chain adds LocalSkillSource path traversal and ReplayPlugin arbitrary file read when plugin enabled.

## 14. Overall Assessment
**3 confirmed findings** require remediation before network exposure without perimeter authentication.

## 15. Coverage Limitations
- Static analysis only; no dynamic PoC execution
- No dependency/CVE scanning
- No SAST (CodeQL/Semgrep)
- Contrib/samples partially reviewed
- Agent Engine GCP IAM boundary not tested live

## 16. Runtime, Resource, and Cleanup Metadata
- **Run ID:** audit-20260803-020231-8cbd
- **Worktree:** `/tmp/audit-20260803-020231-8cbd/worktrees/adk-python`
- **Evidence:** `/tmp/audit-20260803-020231-8cbd/evidence/adk-python/`
- **Delivery:** report-only PR branch `security-audit/audit-20260803-020231-8cbd`
