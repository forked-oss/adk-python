# Unauthenticated PubSub and Eventarc Trigger Endpoints

## Summary
Trigger endpoints accept POST requests without signature, JWT, or OIDC verification at the application layer.

## Affected Repository and Revision
forked-oss/adk-python @ `49fdc26e40018a268da43803d555151dafe988b8`

## Entry Point and Evidence Trace
- `POST /apps/{app_name}/trigger/pubsub` — `trigger_routes.py:400`
- `POST /apps/{app_name}/trigger/eventarc` — `trigger_routes.py:466`
- No auth checks before agent invocation

## Impact
Remote unauthenticated agent invocation when endpoints are network-reachable.

## CWE and CVSS
CWE-306; CVSS 4.0 High 8.2

## Remediation
Verify Pub/Sub push JWT and Eventarc OIDC tokens in middleware.
