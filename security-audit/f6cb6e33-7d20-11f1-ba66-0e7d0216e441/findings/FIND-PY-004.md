# BashTool Allows All Commands by Default

## Summary

`BashTool` default policy allows all command prefixes (`"*"`), making HITL confirmation the only gate. Bypassable via FIND-PY-001.

## Affected Repository and Revision

- Repository: forked-oss/adk-python @ `49fdc26e`

## Entry Point and Evidence Trace

1. `adk-python@49fdc26e:src/google/adk/tools/bash_tool.py:49` — `allowed_command_prefixes: tuple[str, ...] = ("*",)`
2. `adk-python@49fdc26e:src/google/adk/tools/bash_tool.py:67` — wildcard bypasses prefix check
3. `adk-python@49fdc26e:src/google/adk/tools/bash_tool.py:177` — `create_subprocess_exec` sink

## CWE and CVSS

- CWE-250 — **Medium (6.0)**

## Remediation

Restrict default allowed prefixes; re-apply HITL validation from `c03f3337`.
