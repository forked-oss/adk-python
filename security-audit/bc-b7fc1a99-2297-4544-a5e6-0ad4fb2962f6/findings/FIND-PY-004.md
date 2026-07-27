# Dev Test GET/DELETE Endpoints Lack Path Traversal Sanitization

## Summary

`create_test` sanitizes `test_name` with `os.path.basename`, but `get_test_content` and `delete_test` do not, allowing `test_name` values like `../../outside.json` to escape the tests directory.

## Evidence

- Sanitized: `adk-python@49fdc26:src/google/adk/cli/dev_server.py:696-697`
- Unsanitized: `adk-python@49fdc26:src/google/adk/cli/dev_server.py:712-744`

## Impact

Read or delete arbitrary files under agent directory parent paths when dev server is reachable.

## CWE and CVSS

- **CWE:** CWE-22
- **CVSS 4.0:** `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:L/VI:L/VA:L/SC:N/SI:N/SA:N` — **5.9 (Medium)**

## Remediation

Apply `os.path.basename` consistently; verify resolved path under `tests_dir`.

## Structured Evidence Record

```json
{"id": "FIND-PY-004", "truth": "confirmed", "controlled_value": "test_name path parameter", "evidence": ["adk-python@49fdc26:src/google/adk/cli/dev_server.py:738"]}
```
