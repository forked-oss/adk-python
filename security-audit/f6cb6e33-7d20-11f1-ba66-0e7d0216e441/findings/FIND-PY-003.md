# Unauthenticated Webhook Triggers

## Summary

Pub/Sub and Eventarc trigger endpoints accept POST requests without JWT/OIDC verification at the application layer.

## Affected Repository and Revision

- Repository: forked-oss/adk-python @ `49fdc26e`

## Entry Point and Evidence Trace

1. `adk-python@49fdc26e:src/google/adk/cli/trigger_routes.py:400` — Pub/Sub trigger
2. `adk-python@49fdc26e:src/google/adk/cli/trigger_routes.py:466` — Eventarc trigger
3. `adk-python@49fdc26e:src/google/adk/cli/trigger_routes.py:444` — `_run_agent_with_retry` without auth

## CWE and CVSS

- CWE-306 — **High (8.7)**

## Remediation

Verify Pub/Sub push JWT and Eventarc OIDC tokens in middleware.
