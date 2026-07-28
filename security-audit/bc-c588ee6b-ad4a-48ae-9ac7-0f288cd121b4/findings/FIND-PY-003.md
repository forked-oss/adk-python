# Unauthenticated Pub/Sub and Eventarc trigger endpoints

## Summary
`trigger_routes.py` exposes `/trigger/pubsub` and `/trigger/eventarc` without verifying push subscription authenticity or Eventarc authorization, allowing unauthenticated agent invocation when routes are reachable.

## Affected Repository and Revision
- Repository: forked-oss/adk-python
- Revision: 49fdc26e40018a268da43803d555151dafe988b8

## Technical Details
- `src/google/adk/cli/trigger_routes.py` — trigger endpoints registered on FastAPI app
- No OIDC/JWT validation for Pub/Sub push documented in handler

Evidence: `adk-python@49fdc26e:src/google/adk/cli/trigger_routes.py:15-20`

## Impact
Unauthorized agent invocations and resource exhaustion via trigger endpoints.

## CWE and CVSS
- CWE-306
- CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N (7.5 High)

## Remediation
Validate Pub/Sub push JWT; restrict trigger routes to authenticated internal networks or Cloud Run IAM.
