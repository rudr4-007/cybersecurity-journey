# SOC Operations, Alert Triage and Incident Handling

## SOC operating model

A Security Operations Centre monitors telemetry, triages alerts, investigates suspicious activity, coordinates response and improves detection. Roles vary: Tier 1 triage, Tier 2 investigation, Tier 3 detection/threat hunting/engineering, incident commander, DFIR specialist, threat intelligence and SOC engineering. Small organisations combine responsibilities.

## Telemetry sources

Endpoint process/file/registry events; authentication and identity logs; DNS/proxy/firewall/VPN; network flow and packet metadata; cloud audit trails; SaaS activity; application/API logs; email security; vulnerability inventory and asset context. Telemetry must have source identity, timestamps, parsing, retention and health monitoring.

## Alert triage

1. Confirm alert rule and triggering fields.
2. Identify affected asset, user, process, IP, domain and time window.
3. Check asset criticality, owner and expected activity.
4. Pivot to related endpoint, identity, DNS, network and cloud events.
5. Compare with baseline and known change windows.
6. Assess confidence, impact, scope and potential persistence.
7. Escalate or close with evidence and rationale.

Do not close an alert solely because an IP is internal or a process is signed. Legitimate tools can be abused; malicious activity can use common binaries and valid accounts.

## Incident severity

Severity depends on business impact, data sensitivity, scope, privileged access, active threat, operational disruption and confidence. Classify incident types such as malware, account compromise, data exposure, cloud misconfiguration, business email compromise, insider threat, denial of service and supply-chain compromise.

## Incident response lifecycle

Prepare; detect/analyse; contain; eradicate; recover; and conduct post-incident improvement. NIST guidance and organisational procedures may use different phase naming, but the core work is similar.

- **Containment:** limit spread/impact while preserving evidence and operations.
- **Eradication:** remove root cause, persistence, compromised credentials and vulnerable components.
- **Recovery:** restore trusted services, monitor recurrence and confirm business readiness.
- **Lessons learned:** improve controls, playbooks, telemetry, training and architecture.

## Evidence handling

Preserve original logs, endpoint artifacts, images and network captures. Record who collected it, when, source, method, tool/version, hash, storage and access. Use chain of custody where legal/regulatory requirements demand it. Do not alter original evidence; work on verified copies.

## Playbooks

A playbook defines trigger, roles, decision points, evidence, communication, containment options, escalation and recovery. Exercise playbooks with tabletop or technical simulations. Make sure actions are reversible and do not destroy business data.

## Metrics

Useful measures include time to acknowledge, time to triage, time to contain, alert precision, false positive rate, telemetry coverage, incident recurrence, playbook completion and vulnerability remediation time. Metrics can be gamed; define what they measure and pair quantitative data with quality review.
