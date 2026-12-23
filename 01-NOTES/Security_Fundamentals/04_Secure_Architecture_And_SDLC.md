# Secure Architecture, Threat Modelling and the Software Development Lifecycle

## Security by design

Security should be a design property, not a final scanner step. Define assets, trust boundaries, security goals, identities, data classification, failure behaviour, dependencies and operational responsibilities. Prefer simple architectures with few trust transitions and clear ownership.

## Architecture review

For every component ask: what identity does it run as? What data can it read/write? Which networks can reach it? Which secrets does it hold? What inputs cross the boundary? How is it updated? What happens during failure? Where are logs stored? Can operators recover securely?

## Threat modelling methods

STRIDE classifies spoofing, tampering, repudiation, information disclosure, denial of service and elevation of privilege. Attack trees model paths to an attacker goal. Data-flow diagrams show entities, processes, stores, flows and trust boundaries. Abuse cases describe how legitimate features can be misused. Privacy threat models include data minimisation, linkability and unwanted disclosure.

## Secure software lifecycle

1. Requirements: security/privacy requirements, abuse cases and compliance constraints.
2. Design: architecture review, threat model, trust boundaries and dependency decisions.
3. Implementation: secure coding standards, peer review and secret handling.
4. Verification: unit/integration/security tests, SAST, DAST, SCA, IaC/container scans and fuzzing where appropriate.
5. Release: signed artefacts, provenance, least-privilege CI, approvals and rollback.
6. Operations: telemetry, vulnerability response, patching, backup and incident handling.
7. Retirement: revoke credentials, archive evidence and remove data/resources securely.

## Code review

Review for input validation, output encoding, authorization, error paths, secrets, cryptography, concurrency, resource limits, logging, dependency use and dangerous APIs. Look beyond changed lines when a change alters a security boundary. Require tests for the vulnerability and its fix.

## Secure coding patterns

- Prefer prepared SQL and safe serializers.
- Use allowlists and schema validation at trust boundaries.
- Perform server-side authorization on every resource/action.
- Encode output for HTML, JavaScript, URL, CSS or SQL context as appropriate.
- Use safe file-path resolution and storage outside executable web roots.
- Use secure random generators and standard cryptographic libraries.
- Use least-privilege identities and short-lived credentials.
- Set timeouts, request/body-size caps and concurrency limits.
- Fail closed for authorization, but preserve availability and safe recovery paths.

## SAST, DAST and SCA

SAST analyses source/bytecode without running the application; it can identify patterns but has false positives and blind spots. DAST tests a running application from outside; it may miss unlinked paths and cannot fully infer business logic. SCA identifies third-party components, versions and known vulnerabilities/licence risks. All results require triage, reachability analysis, exploitability context and remediation validation.

## Secure release and provenance

Protect source repositories, branch settings, CI identities, build runners, registries and release keys. Pin dependencies and actions, verify provenance, minimise CI permissions, separate secrets by environment, avoid untrusted pull-request secrets and publish SBOMs where useful.

## Vulnerability management

Maintain an asset/component inventory, intake channel, triage process, severity rationale, owner, due date, mitigation, fix version and retest result. A vulnerability is not closed merely because a ticket says “patched”; validate the deployed version and relevant configuration.
