# Unauthenticated Pub/Sub and Eventarc trigger endpoints

## Summary
`trigger_routes.py` registers PubSub and Eventarc webhook endpoints that invoke agents without push-token or signature verification.

## Affected Repository and Revision
- Repository: forked-oss/adk-python
- Revision: 49fdc26e40018a268da43803d555151dafe988b8

## Affected Feature
`TriggerRouter` — `/apps/{app_name}/trigger/pubsub`, `/apps/{app_name}/trigger/eventarc`

## Threat Scenario
Attacker POSTs crafted trigger payload to exposed endpoint, causing agent execution with attacker-controlled message content.

## Technical Details
- `adk-python@49fdc26e:src/google/adk/cli/trigger_routes.py:400-413` — PubSub trigger handler, no JWT verification
- `adk-python@49fdc26e:src/google/adk/cli/trigger_routes.py:466` — Eventarc trigger similarly unauthenticated
- `adk-python@49fdc26e:src/google/adk/cli/trigger_routes.py:433-448` — decoded message passed to agent run
- `adk-python@49fdc26e:src/google/adk/cli/trigger_routes.py:297-302` — auto-creates sessions

## Impact
Unauthorized agent execution, resource consumption, potential data exfiltration via agent tools.

## CWE and CVSS
- CWE-306
- CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:L/VI:H/VA:L/SC:N/SI:N/SA:N — 8.3 (High)

## Remediation
Verify Pub/Sub push OIDC token; validate Eventarc source authenticity; require shared secret or mTLS.

## References
- Evidence: `adk-python@49fdc26e:src/google/adk/cli/trigger_routes.py:400`

## Structured Evidence Record
- Entry point: POST trigger routes
- Guards evaluated: none
- Deployment prerequisite: `--trigger_sources` enabled and server network-reachable
