# HITL Confirmation Bypass Regression

## Summary
be5828f3 reverted c03f3337 security fix.

## Evidence
- adk-python@49fdc26e:src/google/adk/flows/llm_flows/request_confirmation.py:53
- adk-python@49fdc26e:src/google/adk/flows/llm_flows/request_confirmation.py:167
- adk-python@49fdc26e:src/google/adk/cli/api_server.py:1256

## CWE and CVSS
CWE-287; CVSS 4.0: 9.3 Critical
