# OpenAPI REST Tool Fetches Arbitrary URLs Without SSRF Filtering

## Summary

`RestApiTool` executes HTTP requests to URLs defined in OpenAPI specifications without blocking private IP ranges or localhost, unlike `load_web_page` which implements DNS pinning and IP filtering.

## Evidence

- `adk-python@49fdc26:src/google/adk/tools/load_web_page.py:120-202` (SSRF mitigations)
- `adk-python@49fdc26:src/google/adk/tools/openapi_tool/openapi_spec_parser/rest_api_tool.py` (no equivalent filters)

## Impact

SSRF to internal services when agent uses OpenAPI tool with attacker-influenced spec or parameters.

## CWE and CVSS

- **CWE:** CWE-918
- **CVSS 4.0:** **5.9 (Medium)**

## Remediation

Reuse SSRF validation from `load_web_page` in REST tool HTTP client.

## Structured Evidence Record

```json
{"id": "FIND-PY-005", "truth": "confirmed", "evidence": ["adk-python@49fdc26:src/google/adk/tools/openapi_tool/openapi_spec_parser/rest_api_tool.py:405"]}
```
