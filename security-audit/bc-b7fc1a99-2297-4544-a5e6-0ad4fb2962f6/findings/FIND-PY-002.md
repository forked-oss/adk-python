# Unauthenticated PubSub and Eventarc Trigger Endpoints

## Summary

`trigger_pubsub` and `trigger_eventarc` accept POST requests without verifying PubSub push JWT or Eventarc OIDC tokens.

## Evidence

`adk-python@49fdc26:src/google/adk/cli/trigger_routes.py:400-462` (pubsub), `466-579` (eventarc)

## Impact

Unauthorized agent execution via forged push payloads when triggers enabled and server exposed.

## CWE and CVSS

- **CWE:** CWE-306
- **CVSS 4.0:** **6.9 (Medium)** — High audit priority.

## Remediation

Verify GCP push authentication tokens per vendor documentation.

## Structured Evidence Record

```json
{"id": "FIND-PY-002", "truth": "confirmed", "entry_point": "POST /apps/{app_name}/trigger/pubsub", "evidence": ["adk-python@49fdc26:src/google/adk/cli/trigger_routes.py:411"]}
```
