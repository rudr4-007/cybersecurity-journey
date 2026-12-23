# Application Security Engineering (AppSec)

## AppSec scope

Application Security is the engineering discipline of reducing software risk across requirements, architecture, source code, dependencies, deployment and operations. It includes vulnerability testing, secure design, threat modelling, code review, developer enablement, vulnerability management and security architecture.

## Secure requirements

Define authentication, authorization, data classification, privacy, audit, availability, secure recovery, logging, retention, dependency and compliance requirements before implementation. Include abuse cases and non-functional requirements such as rate limits, maximum payload, timeout and recovery objectives.

## Architecture and trust boundaries

Map browser, API, backend, identity provider, databases, queues, storage, third-party APIs and CI/CD. Mark data flows and trust boundaries. Identify service identity, secrets, network path and data ownership. Avoid shared database superuser accounts and broad cross-service trust.

## Code review areas

Input validation; output encoding; authentication and authorization; session lifecycle; cryptography; file and process handling; SQL/NoSQL queries; logging; error handling; concurrency; deserialisation; dependency use; business workflows; and resource limits. Review security-critical code with tests and context, not keyword search alone.

## SAST

Static Application Security Testing analyses source or compiled artefacts without executing the application. It may use pattern rules, taint analysis, data-flow analysis and semantic models. Common findings include injection, path traversal, insecure cryptography and hard-coded secrets. Results depend on language/framework modelling and build configuration. Triage exploitability and data flow; do not suppress without rationale.

Tools include Semgrep, CodeQL and language-specific analysers. Community/free use and hosted features can differ; check current terms. Write custom rules only with tests and clear scope.

## DAST and interactive testing

DAST tests a running application using requests, browser automation or proxy instrumentation. It can identify exposed routes, headers, TLS, injection patterns and workflow issues but may miss unreachable routes, multi-step logic and role boundaries. Use synthetic accounts and lab/test environments. Burp Community and OWASP ZAP support manual inspection; automated scans can disrupt applications.

## SCA and dependency security

Software Composition Analysis inventories direct/transitive dependencies, versions, licences and known vulnerabilities. Risk depends on affected code paths, reachability, exposure, exploitability and available mitigation. Keep manifests/lockfiles current, monitor advisories, remove unused packages, pin versions and update promptly.

## Secrets management

Never commit credentials. Use dedicated secret managers, workload identity, short-lived tokens, least privilege, audit logs and rotation. If a secret is committed, rotate/revoke it immediately; deleting the line does not remove it from Git history or forks.

## API and authorization design

Enforce object-, function- and property-level access checks at the server. Validate tenant context from authenticated identity. Use safe error models, idempotency, rate limits, schema validation and webhook signatures. See the dedicated API note.

## Vulnerability lifecycle

Intake -> reproduce -> classify -> assess reachability/impact -> assign owner -> fix/mitigate -> test regression -> deploy -> verify -> close. Define SLAs by risk and regulatory requirements. Track exceptions with owner, rationale, expiry and compensating controls.

## Security champions and developer enablement

Provide reusable secure libraries, templates, threat-model sessions, code examples, office hours and clear remediation guidance. Measure recurring root causes and improve developer workflows. Security is most effective when controls are integrated into normal engineering rather than relying on a late approval gate.
