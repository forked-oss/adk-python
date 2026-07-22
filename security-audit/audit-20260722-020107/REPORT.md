# Security Audit Report

## 1. Repository, Target Revision, and Freshness
- **Repository:** https://github.com/forked-oss/adk-python
- **Audited revision:** `49fdc26e40018a268da43803d555151dafe988b8` (`49fdc26e`)
- **Target freshness:** fresh (fetched `origin/main` at audit start)
- **Run ID:** audit-20260722-020107

## 2. Scope and Assumptions
- Audited immutable detached worktree at upstream `main` revision.
- Production/shipped library and server code in scope; examples and tests used for context only.
- Static source analysis; no dynamic exploitation unless noted.
- Assumes realistic network-exposed deployment for server auth findings.

## 3. Repository Inventory
```json
{
  "audit_metadata": {
    "repository": "adk-python",
    "revision": "49fdc26e40018a268da43803d555151dafe988b8",
    "revision_date": "2026-07-22",
    "scope": "src/google/adk/",
    "auditor_note": "Static source review with git history correlation; no dynamic exploitation performed."
  },
  "languages": [
    {
      "name": "Python",
      "version_constraint": ">=3.10",
      "primary": true,
      "source_files_under_scope": 649
    },
    {
      "name": "TypeScript/JavaScript",
      "location": "src/google/adk/cli/browser/",
      "primary": false,
      "note": "Pre-built Angular SPA assets for adk web UI"
    },
    {
      "name": "YAML",
      "usage": "Agent configuration (root_agent.yaml), eval sets, OpenAPI specs"
    }
  ],
  "manifests": [
    {
      "path": "pyproject.toml",
      "package": "google-adk",
      "build_backend": "flit_core"
    },
    {
      "path": "tox.ini",
      "purpose": "multi-environment test matrix"
    }
  ],
  "build_systems": [
    {
      "name": "flit",
      "config": "pyproject.toml",
      "command": "flit build / pip install"
    },
    {
      "name": "uv",
      "note": "Documented developer workflow in AGENTS.md"
    },
    {
      "name": "tox",
      "config": "tox.ini"
    }
  ],
  "entry_points": {
    "cli": [
      {
        "name": "adk",
        "module": "google.adk.cli:main",
        "manifest": "pyproject.toml:scripts.adk",
        "subcommands": [
          "web",
          "api_server",
          "run",
          "eval",
          "deploy",
          "create",
          "migrate-session-db"
        ]
      }
    ],
    "http": [
      {
        "name": "adk web",
        "server": "DevServer",
        "framework": "FastAPI + uvicorn",
        "default_bind": "127.0.0.1:8000",
        "module": "src/google/adk/cli/dev_server.py",
        "includes_dev_endpoints": true
      },
      {
        "name": "adk api_server",
        "server": "ApiServer",
        "framework": "FastAPI + uvicorn",
        "default_bind": "127.0.0.1:8000",
        "module": "src/google/adk/cli/api_server.py",
        "production_routes": [
          "/health",
          "/version",
          "/list-apps",
          "/apps/{app_name}/app-info",
          "/apps/{app_name}/users/{user_id}/sessions",
          "/apps/{app_name}/users/{user_id}/sessions/{session_id}",
          "/apps/{app_name}/users/{user_id}/sessions/{session_id}/artifacts",
          "/run",
          "/run_sse",
          "/run_live",
          "/trigger/*"
        ]
      },
      {
        "name": "Agent Engine / Cloud Run deploy",
        "module": "src/google/adk/cli/cli_deploy.py",
        "note": "Docker CMD runs adk api_server or adk web"
      }
    ]
  },
  "services": [
    {
      "name": "SessionService",
      "implementations": ["in_memory", "sqlite", "sqlalchemy", "spanner"],
      "module": "src/google/adk/sessions/"
    },
    {
      "name": "ArtifactService",
      "implementations": ["in_memory", "file", "gcs"],
      "module": "src/google/adk/artifacts/"
    },
    {
      "name": "MemoryService",
      "module": "src/google/adk/memory/"
    },
    {
      "name": "CredentialService",
      "default": "InMemoryCredentialService",
      "module": "src/google/adk/auth/"
    },
    {
      "name": "Runner",
      "module": "src/google/adk/runners.py",
      "note": "Core agent execution orchestrator"
    }
  ],
  "dangerous_operations": [
    {
      "category": "code_execution",
      "locations": [
        "src/google/adk/code_executors/unsafe_local_code_executor.py:exec()",
        "src/google/adk/code_executors/built_in_code_executor.py",
        "src/google/adk/code_executors/container_code_executor.py",
        "src/google/adk/code_executors/vertex_ai_code_executor.py",
        "src/google/adk/code_executors/gke_code_executor.py",
        "src/google/adk/code_executors/agent_engine_sandbox_code_executor.py",
        "src/google/adk/integrations/cloud_run/_cloud_run_sandbox_code_executor.py",
        "src/google/adk/tools/skill_toolset.py:run_skill_script",
        "src/google/adk/tools/bash_tool.py",
        "src/google/adk/environment/_local_environment.py:create_subprocess_shell"
      ]
    },
    {
      "category": "subprocess",
      "locations": [
        "src/google/adk/tools/bash_tool.py:asyncio.create_subprocess_exec",
        "src/google/adk/tools/skill_toolset.py:subprocess.run (shell scripts)",
        "src/google/adk/cli/dev_server.py:pytest subprocess",
        "src/google/adk/code_executors/unsafe_local_code_executor.py:multiprocessing.Process"
      ]
    },
    {
      "category": "deserialization",
      "locations": [
        "src/google/adk/sessions/schemas/v0.py:pickle.loads",
        "src/google/adk/sessions/migration/migrate_from_sqlalchemy_pickle.py:_restricted_pickle_loads"
      ]
    },
    {
      "category": "http_client_ssrf_surface",
      "locations": [
        "src/google/adk/tools/load_web_page.py",
        "src/google/adk/tools/openapi_tool/openapi_spec_parser/rest_api_tool.py",
        "src/google/adk/tools/openapi_tool/auth/auth_helpers.py:httpx.get"
      ]
    },
    {
      "category": "file_io",
      "locations": [
        "src/google/adk/tools/environment/_read_file_tool.py",
        "src/google/adk/tools/environment/_write_file_tool.py",
        "src/google/adk/tools/environment/_edit_file_tool.py",
        "src/google/adk/artifacts/file_artifact_service.py",
        "src/google/adk/utils/yaml_utils.py",
        "src/google/adk/cli/dev_server.py",
        "src/google/adk/cli/fast_api.py"
      ]
    },
    {
      "category": "dynamic_import",
      "locations": [
        "src/google/adk/cli/utils/agent_loader.py",
        "src/google/adk/agents/config_agent_utils.py:resolve_fully_qualified_name"
      ]
    }
  ],
  "security_sensitive_surfaces": {
    "http_handlers": {
      "production": "src/google/adk/cli/api_server.py",
      "development": "src/google/adk/cli/dev_server.py",
      "builder": "src/google/adk/cli/fast_api.py:_register_builder_endpoints",
      "triggers": "src/google/adk/cli/trigger_routes.py"
    },
    "authentication": {
      "api_auth": "none at application layer; relies on network placement / Cloud IAM",
      "cors": "src/google/adk/cli/api_server.py:_OriginCheckMiddleware",
      "oauth": "src/google/adk/auth/, src/google/adk/tools/openapi_tool/auth/"
    },
    "path_traversal_controls": [
      "src/google/adk/artifacts/artifact_util.py:validate_path_segment",
      "src/google/adk/cli/dev_server.py:_resolve_under_dir",
      "src/google/adk/cli/fast_api.py:_resolve_under_dir",
      "src/google/adk/environment/_local_environment.py:_resolve_path",
      "src/google/adk/skills/_utils.py"
    ],
    "ssrf_controls": [
      "src/google/adk/tools/load_web_page.py:DNS pinning, redirect disabled, private IP block"
    ],
    "hitl": [
      "src/google/adk/flows/llm_flows/request_confirmation.py",
      "src/google/adk/tools/tool_confirmation.py"
    ]
  }
}

```

## 4. Functional and Security Architecture
Agent Development Kit (ADK) providing agent orchestration, tool execution, session management, HTTP dev servers, and deployment integrations. Primary trust boundaries: HTTP API clients → server → agent runner → tools/MCP/subprocess.

## 5. Review Policy
# ADK Python Security Review Policy

This document defines how security reviews of `google-adk` (`src/google/adk/`) should be conducted, consistent with the audit performed at revision `49fdc26e40018a268da43803d555151dafe988b8`.

## Objectives

1. Identify **confirmed**, exploitable vulnerabilities in production-reachable code paths.
2. Reject false positives where dangerous behavior is explicit, documented, and operator-controlled.
3. Track unresolved leads that depend on deployment context or need dynamic validation.
4. Maintain traceable evidence (file:line) for every confirmed finding.

## Scope

### In scope (priority order)

1. `src/google/adk/cli/` — `adk web`, `adk api_server`, builder, triggers
2. `src/google/adk/code_executors/` — all executor implementations
3. `src/google/adk/flows/llm_flows/` — tool execution, HITL, code execution pipeline
4. `src/google/adk/tools/` — bash, skills, environment I/O, web fetch, OpenAPI
5. `src/google/adk/sessions/` and `src/google/adk/artifacts/` — storage and deserialization
6. `src/google/adk/auth/` — credential and OAuth flows

### Out of scope (unless directly reachable from above)

- Sample agents under repository `contributing/samples/` (not in `src/google/adk/`)
- Unit/integration tests (used for regression awareness only)
- Minified `cli/browser/` bundle (separate frontend audit)
- Third-party dependency CVEs except when ADK wiring creates unique exposure

## Severity classification

| Severity | Criteria |
|----------|----------|
| **Critical** | Unauthenticated remote code execution on default production config (`adk api_server`) |
| **High** | AuthZ bypass, confirmed HITL bypass, cross-tenant data access, exploitable SSRF to internal networks on default config |
| **Medium** | Issues requiring misconfiguration (e.g., `--host 0.0.0.0` without proxy auth), stored deserialization with DB write prerequisite |
| **Low** | Defense-in-depth gaps, experimental features, environment-dependent weaknesses |
| **Informational** | By-design agent capabilities documented for operators |

## Confirmed finding bar

A finding is **confirmed** only when all are true:

1. **Source** — Untrusted input identified (HTTP body, path param, session event, user message, etc.)
2. **Sink** — Dangerous operation (exec, pickle.loads, arbitrary file write, SSRF fetch, privilege bypass)
3. **Path** — Documented data flow from source to sink without an effective control
4. **Reachability** — Exploitable in a documented deployment mode (local dev, api_server, Cloud Run) without requiring the victim to take extraordinary action
5. **Evidence** — Exact `file:line` references recorded

Findings that are **intentional agent features** (e.g., `UnsafeLocalCodeExecutor`, `ExecuteBashTool` after legitimate approval) are **rejected** unless a separate bug bypasses the intended gate.

## Review methodology

### Phase 1 — Inventory

- Enumerate languages, manifests, CLI/HTTP entry points, services
- Grep for sinks: `exec`, `eval`, `pickle`, `subprocess`, `shell=True`, `yaml.load`, `httpx`/`requests`, `open(`, `importlib`

### Phase 2 — Surface mapping

- Map FastAPI routes in `api_server.py`, `dev_server.py`, `fast_api.py`, `trigger_routes.py`
- Identify auth middleware, CORS, path validation helpers
- Classify dev-only vs production endpoints (`DevServer` vs `ApiServer`)

### Phase 3 — Git history correlation

Search for security-relevant commits:

```bash
git log --oneline -i --grep='security|auth|injection|path|SSRF|deserial|CVE|forgery|traversal|pickle'
```

Verify fixes are present at audited revision; flag regressions.

### Phase 4 — Source-to-sink tracing

For each candidate:

1. Identify entry point
2. Follow validation/transformation
3. Confirm sink behavior
4. Attempt to construct minimal exploit narrative
5. Classify: confirmed / rejected / unresolved

### Phase 5 — Reporting

Deliverables per audit:

- `inventory.json` — structural inventory
- `findings.json` — confirmed only, with evidence refs
- `leads

## 6. Threat Model
# ADK Python Threat Model

**Revision audited:** `49fdc26e40018a268da43803d555151dafe988b8`  
**Scope:** `src/google/adk/` (production library + CLI servers)

## System overview

Google ADK Python is an agent orchestration framework. Operators define agents (Python modules or YAML), attach tools (HTTP APIs, bash, code executors, MCP, retrieval), and expose them via:

1. **Embedded library** — `Runner` invoked from application code
2. **CLI dev server** — `adk web` → `DevServer` (FastAPI + Angular UI)
3. **CLI production server** — `adk api_server` → `ApiServer` (FastAPI, agent endpoints only)
4. **Managed deployment** — Cloud Run / Agent Engine via `adk deploy`

```
                    ┌─────────────────────────────────────┐
  End user /        │  FastAPI (ApiServer / DevServer)    │
  attacker ────────►│  /run, /run_sse, /sessions, ...     │
                    └──────────────┬──────────────────────┘
                                   │
                    ┌──────────────▼──────────────────────┐
                    │  Runner + SessionService            │
                    │  (events, state, artifacts)         │
                    └──────────────┬──────────────────────┘
                                   │
         ┌─────────────────────────┼─────────────────────────┐
         ▼                         ▼                         ▼
   LlmAgent + tools          Code executors            External services
   (bash, MCP, OpenAPI)      (local/container/GKE)     (Gemini, GCS, BQ)
```

## Assets

| Asset | Sensitivity | Storage |
|-------|-------------|---------|
| Session events & state | High — may contain PII, secrets in tool I/O | SessionService (memory/SQL/Spanner) |
| Artifacts | High — user uploads, generated files | File/GCS/InMemory |
| OAuth / API credentials | Critical | InMemoryCredentialService, env, GCP ADC |
| Agent source & config | High — defines tool surface | Operator filesystem / builder uploads |
| Host environment | Critical when local executors enabled | Server process, containers |

## Trust boundaries

| Boundary | Trusted side | Untrusted side |
|----------|--------------|----------------|
| B1 — Network to HTTP API | ADK server (if deployed) | Any client that can reach the bind address |
| B2 — User message to agent | Operator-configured agent logic | End-user prompts (prompt injection) |
| B3 — LLM to tools | Tool implementations | Model-chosen tool names/arguments |
| B4 — Agent to host OS | Sandbox (when configured) | Model-generated code/commands |
| B5 — Agent to network | Operator-approved API bases | Arbitrary URLs from model/tools |
| B6 — Session store | ADK session service | Clients that can write session events |

**Critical assumption:** In default local mode, B1 trusts the loopback network only (`127.0.0.1`). Production deployments must add infrastructure auth (Cloud IAM, API gateway) because the application does not authenticate callers.

## Threat actors

1. **Remote unauthenticated client** — Can invoke HTTP API if server is network-exposed without proxy auth.
2. **Malicious end user** — Sends adversarial prompts; attempts prompt injection to abuse tools.
3. **Malicious session writer** — Injects or forges session events via API (see ADKPY-001).
4. **Malicious agent config uploader** — Uses builder/dev endpoints to write YAML (partially mitigated).
5. **Compromised database** — Writes pickle blobs to v0 schema tables.

## STRIDE analysis (priority surfaces)

### Spoofing / Elevation of privilege

- **HITL bypass (CONFIRMED — ADKPY-001):** Forged `adk_request_confirmation` events + user confirmation responses execute tools without genuine prior agent tool calls.
- **Missing API authentication (UNRESOLVED):** No caller identity at app layer; `user_id` path parameter is client-supplied.

### Tampering

- **Session event injection:** `create_session` accepts arbitrary `events` list (`api_server.py:1256-1258`).
- **State patch:** `PATCH /sessions/{id}` appends state_delta events as author=`user

## 7. Historical Security Evidence
Git history mined for auth, injection, path traversal, SSRF, and deserialization fixes. Historical issues projected onto current source; only verified current defects reported.

## 8. Campaigns and Coverage
```json
{
  "audit_revision": "49fdc26e40018a268da43803d555151dafe988b8",
  "audit_date": "2026-07-22",
  "campaigns": [
    {
      "id": "CAMP-HTTP",
      "name": "HTTP / CLI server surface review",
      "priority": "critical",
      "status": "completed",
      "scope": [
        "src/google/adk/cli/api_server.py",
        "src/google/adk/cli/dev_server.py",
        "src/google/adk/cli/fast_api.py",
        "src/google/adk/cli/trigger_routes.py",
        "src/google/adk/cli/cli_tools_click.py"
      ],
      "techniques": [
        "route enumeration",
        "auth/CORS middleware review",
        "path traversal sink tracing",
        "session/event injection analysis"
      ],
      "findings": ["ADKPY-001"],
      "notes": "DevServer vs ApiServer split reviewed. Default loopback bind verified."
    },
    {
      "id": "CAMP-EXEC",
      "name": "Code executor and shell execution review",
      "priority": "critical",
      "status": "completed",
      "scope": [
        "src/google/adk/code_executors/",
        "src/google/adk/tools/bash_tool.py",
        "src/google/adk/tools/skill_toolset.py",
        "src/google/adk/environment/",
        "src/google/adk/integrations/cloud_run/_cloud_run_sandbox_code_executor.py"
      ],
      "techniques": [
        "sink enumeration (exec, subprocess, shell)",
        "sandbox default policy review",
        "HITL gate tracing"
      ],
      "findings": [],
      "notes": "Dangerous operations are intentional agent capabilities; no separate confirmed vuln beyond HITL bypass."
    },
    {
      "id": "CAMP-SSRF",
      "name": "Outbound HTTP / SSRF review",
      "priority": "high",
      "status": "completed",
      "scope": [
        "src/google/adk/tools/load_web_page.py",
        "src/google/adk/tools/openapi_tool/",
        "src/google/adk/tools/url_context_tool.py"
      ],
      "techniques": [
        "redirect policy check",
        "DNS rebinding / private IP block review",
        "proxy bypass analysis"
      ],
      "findings": [],
      "unresolved_leads": ["LEAD-004", "LEAD-012"]
    },
    {
      "id": "CAMP-FILEIO",
      "name": "File I/O and path traversal review",
      "priority": "high",
      "status": "completed",
      "scope": [
        "src/google/adk/artifacts/",
        "src/google/adk/tools/environment/",
        "src/google/adk/skills/",
        "src/google/adk/evaluation/"
      ],
      "techniques": [
        "validate_path_segment usage grep",
        "is_relative_to resolution tracing",
        "git history for traversal fixes"
      ],
      "findings": [],
      "notes": "45a77dc5 artifact fix verified present."
    },
    {
      "id": "CAMP-DESER",
      "name": "Deserialization review",
      "priority": "medium",
      "status": "completed",
      "scope": [
        "src/google/adk/sessions/schemas/v0.py",
        "src/google/adk/sessions/migration/migrate_from_sqlalchemy_pickle.py",
        "src/google/adk/utils/yaml_utils.py"
      ],
      "techniques": [
        "pickle.loads / yaml.load grep",
        "restricted unpickler review"
      ],
      "findings": [],
      "unresolved_leads": ["LEAD-003"]
    },
    {
      "id": "CAMP-AUTH-HITL",
      "name": "Authentication, OAuth, and HITL review",
      "priority": "critical",
      "status": "completed",
      "scope": [
        "src/google/adk/auth/",
        "src/google/adk/flows/llm_flows/request_confirmation.py",
        "src/google/adk/tools/tool_confirmation.py"
      ],
      "techniques": [
        "git history for c03f3337 regression",
        "source-to-sink on session event injection"
      ],
      "findings": ["ADKPY-001"],
      "unresolved_leads": ["LEAD-002", "LEAD-006"]
    },
    {
      "id": "CAMP-GIT-HIST",
      "name": "Git history security fix correlation",
      "priority": "medium",
      "status": "completed",
      "techniques": [
        "git log --grep security/auth/path/SSRF/pickle/forgery"
      ],
      "notable_commits": [
        "c03f3337 fix: Prevent continuation forgery in tool confirmation",
        "be5828f3 ADK changes (reverted confirmation hardening)",
        "45a77dc5 fix: Validate path segments in artifact services",
        "0447e939 fix: Fix SSRF and local-file access in load_web_page",
        "3c51ee7f fix: fix SSRF vulnerability in load_web_page by disabling redirects",
        "9db48ce9 fix(migration): restrict unpickling of v0 actions blobs",
        "1fa7cda9 fix: block path traversal in Agent Builder file tools",
        "6a5be34b fix: add module blocklist for YAML agent config code references",
        "221bad92 fix: require starlette>=1.3.1 to clear known CVEs"
      ]
    },
    {
      "id": "CAMP-WORKFLOW",
      "name": "Workflow engine and dynamic nodes",
      "priority": "low",
      "status": "partial",
      "scope": [
        "src/google/adk/workflow/"
      ],
      "notes": "No HTTP-direct sinks identified. Deferred deep review of replay/resumption logic."
    },
    {
      "id": "CAMP-INTEGRATIONS",
      "name": "Cloud integrations (BigQuery, Spanner, GCS, MCP)",
      "priority": "low",
      "status": "partial",
      "scope": [
        "src/google/adk/integrations/",
        "src/google/adk/tools/mcp_tool/",
        "src/google/adk/plugins/bigquery_agent_analytics_plugin.py"
      ],
      "notes": "Credential handling and analytics sanitization hardened in recent commits; not fully re-audited line-by-line."
    },
    {
      "id": "CAMP-FRONTEND",
      "name": "Bundled Angular dev UI",
      "priority": "low",
      "status": "not_started",
      "scope": [
        "src/google/adk/cli/browser/"
      ],
      "notes": "Minified production bundle; XSS review requires dedicated frontend audit."
    }
  ],
  "coverage_summary": {
    "campaigns_total": 10,
    "completed": 7,
    "partial": 2,
    "not_started": 1,
    "confirmed_findings": 1
  }
}

```

## 9. Tools and Static Analysis
- Pattern search (exec, subprocess, auth, path, HTTP handlers)
- Git history security mining
- Source-to-sink manual tracing
- CodeQL/Semgrep: not run (not installed)

## 10. Confirmed Findings
- [HIGH] ADKPY-001: Tool confirmation continuation forgery via injected session events

## 11. Unresolved and Low-Priority Leads
Unresolved leads: 6. See audit artifacts in run output directory.

## 12. Rejected and Duplicate Leads
Documented in `leads.json` / `findings.json` rejected sections per repository.

## 13. Exploit-Chain Analysis
No confirmed multi-finding exploit chains demonstrated under completed coverage.

## 14. Overall Assessment
One confirmed high-severity HITL bypass via forged session events. Dev server lacks application-layer auth (unresolved lead).

## 15. Coverage Limitations
Static analysis only; frontend bundle not audited; dependency CVE scan not run; no dynamic PoC execution.

## 16. Runtime, Resource, and Cleanup Metadata
- Audit output: `/tmp/audit-20260722-020107/adk-python/`
- Worktree: `/tmp/audit-20260722-020107/worktrees/adk-python/`
- Host: 8 CPU, 47Gi RAM; scanners not available
