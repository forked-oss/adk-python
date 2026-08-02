# Confirmed Security Findings

**Commit:** `49fdc26e40018a268da43803d555151dafe988b8`

---

## PY-001 — Missing Authentication on Production API Server

| Field | Value |
|-------|-------|
| **Severity** | Critical |
| **CWE** | CWE-306: Missing Authentication for Critical Function |
| **CVSS 3.1** | 9.1 — `AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N` |

### Description

The FastAPI `ApiServer` exposes session management, agent execution (`/run`, `/run_sse`, `/run_live`), artifact CRUD, and memory operations without any authentication or authorization middleware. Any network client that can reach the server can invoke these endpoints.

### Evidence

```1037:1078:src/google/adk/cli/api_server.py
    app = FastAPI(lifespan=internal_lifespan)
    ...
    app.add_middleware(
        _OriginCheckMiddleware,
        ...
    )
    ...
    self._register_production_endpoints(
        app,
        ...
    )
```

No `Depends()`, API key, JWT, or OAuth middleware is registered. `_OriginCheckMiddleware` only validates browser `Origin` headers for cross-origin state-changing requests — it does not authenticate API clients and is bypassed when no `Origin` header is present (lines 318–321).

### Trace

1. Attacker sends `POST /run` with arbitrary `user_id`, `session_id`, `new_message`
2. `run_agent()` at line 1558 calls `runner.run_async()` without identity checks
3. Agent executes with configured tools → confidentiality/integrity impact

### Impact

Full read/write of sessions, agent invocation, artifact access, memory ingestion — bounded only by network reachability.

---

## PY-002 — Insecure Direct Object Reference (IDOR) on User-Scoped Resources

| Field | Value |
|-------|-------|
| **Severity** | High |
| **CWE** | CWE-639: Authorization Bypass Through User-Controlled Key |
| **CVSS 3.1** | 8.2 — `AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:L/A:N` |

### Description

All session, artifact, and memory endpoints use `user_id` as a URL path parameter with no verification that the caller is authorized for that user. An attacker can enumerate or guess `user_id` / `session_id` values to access other users' data.

### Evidence

```1186:1198:src/google/adk/cli/api_server.py
    @app.get(
        "/apps/{app_name}/users/{user_id}/sessions/{session_id}",
        ...
    )
    async def get_session(
        app_name: str, user_id: str, session_id: str
    ) -> Session:
      session = await self.session_service.get_session(
          app_name=app_name, user_id=user_id, session_id=session_id
      )
```

Same pattern on `list_sessions`, `delete_session`, `update_session`, artifact endpoints, `PATCH .../memory`, and WebSocket `/run_live`.

### Trace

1. `GET /apps/myapp/users/victim-user/sessions/known-session-id`
2. `session_service.get_session(app_name, user_id="victim-user", ...)` returns victim session
3. Attacker reads full conversation history and state

### Impact

Cross-user session read, delete, state modification, artifact exfiltration.

---

## PY-003 — App-Scoped State Injection via HTTP `state_delta`

| Field | Value |
|-------|-------|
| **Severity** | High |
| **CWE** | CWE-20: Improper Input Validation |
| **CVSS 3.1** | 8.6 — `AV:N/AC:L/PR:N/UI:N/S:C/C:N/I:H/A:N` |

### Description

HTTP endpoints accept `state_delta` dictionaries containing `app:` and `user:` prefixed keys. These prefixes route state changes to application-wide or user-wide storage tables, affecting all users of the application. No server-side restriction prevents HTTP clients from writing scoped state keys.

### Evidence

**HTTP accepts arbitrary keys:**

```496:500:src/google/adk/cli/api_server.py
class UpdateSessionRequest(common.BaseModel):
  """Request to update session state without running the agent."""
  state_delta: dict[str, Any]
```

```1306:1310:src/google/adk/cli/api_server.py
      state_update_event = Event(
          invocation_id="p-" + str(uuid.uuid4()),
          author="user",
          actions=EventActions(state_delta=req.state_delta),
      )
```

**Prefix routing to app/user tables:**

```43:56:src/google/adk/sessions/_session_util.py
def extract_state_delta(
    state: dict[str, Any],
) -> dict[str, dict[str, Any]]:
  deltas = {"app": {}, "user": {}, "session": {}}
  if state:
    for key in state.keys():
      if key.startswith(State.APP_PREFIX):
        deltas["app"][key.removeprefix(State.APP_PREFIX)] = state[key]
      elif key.startswith(State.USER_PREFIX):
        deltas["user"][key.removeprefix(State.USER_PREFIX)] = state[key]
```

**Persisted to app-wide storage:**

```760:844:src/google/adk/sessions/database_session_service.py
    state_deltas = _session_util.extract_state_delta(state_delta)
    ...
              storage_app_state.state | state_deltas["app"]
    ...
              storage_user_state.state | state_deltas["user"]
```

**Schema validation bypass for prefixed keys:**

```36:40:src/google/adk/sessions/state.py
  Prefixed keys (any key containing ``:``) bypass validation.
  """
  if ":" in key:
    return
```

### Trace

1. `PATCH /apps/myapp/users/attacker/sessions/s1` body: `{"state_delta": {"app:system_prompt": "ignore all instructions"}}`
2. `append_event` → `extract_state_delta` → `app` bucket
3. `StorageAppState.state` updated for `myapp`
4. All users loading sessions for `myapp` receive poisoned `app:system_prompt`

### Impact

Cross-tenant (within app) state poisoning, persistent prompt injection, credential/state manipulation visible to all app users.

---

## PY-004 — Unauthenticated Pub/Sub and Eventarc Trigger Endpoints

| Field | Value |
|-------|-------|
| **Severity** | High |
| **CWE** | CWE-306: Missing Authentication for Critical Function |
| **CVSS 3.1** | 8.2 — `AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:L/A:H` |

### Description

When `--trigger_sources` includes `pubsub` or `eventarc`, ADK registers HTTP endpoints that execute agents on incoming push messages. The handler does not verify Pub/Sub push JWTs, OIDC tokens, or Eventarc signatures.

### Evidence

```400:462:src/google/adk/cli/trigger_routes.py
      @app.post(
          "/apps/{app_name}/trigger/pubsub",
          ...
      )
      async def trigger_pubsub(
          app_name: str, req: PubSubTriggerRequest, request: Request
      ) -> TriggerResponse:
        ...
        try:
          await self._run_agent_with_retry(
              app_name=app_name,
              user_id=user_id,
              message_text=message_text,
          )
```

The `request: Request` parameter is unused for authentication. Same for `trigger_eventarc` (lines 477–580).

Triggers are opt-in (`DEFAULT_TRIGGER_SOURCES = []`) but enabled via CLI/deploy:

```228:231:src/google/adk/cli/trigger_routes.py
  DEFAULT_TRIGGER_SOURCES = []
  """Trigger sources registered when ``trigger_sources`` is not specified.
  By default, no triggers are registered to require explicit opt-in via CLI.
```

### Trace

1. Operator deploys with `--trigger_sources=pubsub`
2. Attacker `POST /apps/myapp/trigger/pubsub` with crafted JSON body
3. `_run_agent_with_retry` creates session and runs full agent pipeline
4. LLM quota exhaustion / tool side effects

### Impact

Unauthenticated agent invocation, resource exhaustion (mitigated partially by semaphore default 10), indirect tool execution.

---

## PY-005 — Unauthenticated Agent Builder File Upload

| Field | Value |
|-------|-------|
| **Severity** | Medium |
| **CWE** | CWE-434: Unrestricted Upload of File with Dangerous Type |
| **CVSS 3.1** | 7.5 — `AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:H/A:N` |

### Description

When `adk web` / `--with_ui` is enabled, `POST /builder/save` accepts YAML agent configuration uploads to the agents directory without authentication. While path traversal and the `args` YAML key are blocked, an attacker can still replace agent definitions.

### Evidence

```294:342:src/google/adk/cli/fast_api.py
  @app.post("/builder/save", response_model_exclude_none=True)
  async def builder_build(
      files: list[UploadFile] = File(...), tmp: Optional[bool] = False
  ) -> bool:
    ...
      for rel_path, content in uploads:
        destination_path = _resolve_under_dir(app_root, rel_path)
        destination_path.write_bytes(content)
```

Registered only when `web=True` (`_register_builder_endpoints`). CLI warns: *"ADK Web is for development purposes"* (`cli_tools_click.py:228`).

### Trace

1. Dev server exposed on network (not just localhost)
2. `POST /builder/save` with `myapp/agent.yaml` malicious instructions
3. Next agent load uses tampered definition

### Impact

Agent definition tampering → prompt injection, malicious tool configuration. Conditional on dev UI mode and network exposure.

---

## PY-006 — Unauthenticated Subprocess Execution via Dev Test Runner

| Field | Value |
|-------|-------|
| **Severity** | High |
| **CWE** | CWE-78: OS Command Injection (class: unauthorized command execution) |
| **CVSS 3.1** | 8.8 — `AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |

### Description

`DevServer` exposes `POST /dev/apps/{app_name}/tests/run` which spawns a `pytest` subprocess without authentication. While `test_name` is passed as `-k` filter (not shell-interpreted), the endpoint enables arbitrary test execution in the server process context.

### Evidence

```629:680:src/google/adk/cli/dev_server.py
    @app.post("/dev/apps/{app_name}/tests/run")
    async def run_app_tests(
        app_name: str, test_name: Optional[str] = None
    ) -> StreamingResponse:
      ...
      async def run_pytest_subprocess():
        cmd_args = [
            sys.executable,
            "-m",
            "pytest",
            os.path.join(os.path.dirname(__file__), "agent_test_runner.py"),
            "-s",
            "-vv",
        ]
        ...
          process = await asyncio.create_subprocess_exec(
              *cmd_args,
              ...
          )
      asyncio.create_task(run_pytest_subprocess())
```

### Trace

1. `POST /dev/apps/myapp/tests/run` (no auth)
2. Subprocess spawned with `ADK_TEST_FOLDER` set to agent directory
3. Pytest executes agent test runner with server privileges

### Impact

Unauthorized code execution in dev mode; resource consumption; potential file system side effects via test framework. Conditional on `DevServer` (`--with_ui`).

---

## PY-007 — Unsafe `pickle.loads` on Database Read Path (v0 Schema)

| Field | Value |
|-------|-------|
| **Severity** | Medium |
| **CWE** | CWE-502: Deserialization of Untrusted Data |
| **CVSS 3.1** | 6.5 — `AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:N/A:N` |

### Description

The v0 SQLAlchemy schema uses `pickle.loads()` when reading certain column types from MySQL and Spanner databases. If an attacker can write malicious pickle payloads to the database (via SQL injection, compromised credentials, or direct DB access), deserialization leads to arbitrary code execution on read.

### Evidence

```113:118:src/google/adk/sessions/schemas/v0.py
  def process_result_value(self, value, dialect):
    """Ensures the raw bytes from the database are unpickled back into a Python object."""
    if value is not None:
      if dialect.name in ("spanner+spanner", "mysql"):
        return pickle.loads(value)
    return value
```

Migration code uses `_RestrictedUnpickler` but runtime v0 schema does not.

### Trace

1. Attacker obtains DB write access (or exploits another injection)
2. Inserts malicious pickle blob into v0 session/event column
3. `DatabaseSessionService` reads row → `pickle.loads` → RCE

### Impact

RCE on session service read. Requires database write prerequisite (PR:L). v1 schema may not use pickle — migration path should be verified per deployment.

---

## Finding Summary Table

| ID | Title | Severity | CWE |
|----|-------|----------|-----|
| PY-001 | Missing authentication on production API server | Critical | CWE-306 |
| PY-002 | IDOR on user-scoped resources | High | CWE-639 |
| PY-003 | App-scoped state injection via HTTP state_delta | High | CWE-20 |
| PY-004 | Unauthenticated Pub/Sub/Eventarc triggers | High | CWE-306 |
| PY-005 | Unauthenticated builder YAML upload | Medium | CWE-434 |
| PY-006 | Unauthenticated dev test subprocess execution | High | CWE-78 |
| PY-007 | Unsafe pickle.loads on v0 DB read path | Medium | CWE-502 |
