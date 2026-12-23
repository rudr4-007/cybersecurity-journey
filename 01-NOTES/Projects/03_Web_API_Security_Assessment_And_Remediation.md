# Project: Web and API Security Assessment with Remediation

## Purpose

Assess a deliberately vulnerable local application or an application you own, then fix findings and demonstrate regression tests. Use OWASP Juice Shop, WebGoat, DVWA or your own development app; keep intentionally vulnerable services off public interfaces.

## Application model

Document browser/frontend, backend routes, auth provider, database, file store, API integrations and reverse proxy. Identify data types, user roles, tenant boundaries, trust transitions and external dependencies.

## Assessment areas

- Authentication and recovery: MFA, reset tokens, rate limits, credential storage.
- Session lifecycle: ID rotation, expiry, cookie flags, logout and reauthentication.
- Access control: object-, function- and property-level authorisation across two synthetic users/tenants.
- Input handling: SQL/NoSQL injection, command/template injection, path traversal and validation.
- Browser security: XSS, CSRF, CORS, CSP, clickjacking and caching.
- File upload/download: content validation, storage path, execution and access checks.
- API behaviour: schema, methods, errors, pagination, rate limits, GraphQL query limits and webhook verification.
- Configuration: TLS, headers, debug mode, default accounts, dependency versions and secrets.
- Business logic: workflow bypass, race conditions, duplicate submissions and tenant isolation.

## Method

Define scope and accounts; map routes and roles; build a request inventory; test each control with minimal synthetic records; record evidence; identify root cause; implement fixes; write regression tests; rerun tests; review adjacent endpoints and API versions.

## Tooling

Browser developer tools, Burp Suite Community, OWASP ZAP, curl, Postman/Insomnia, application logs, unit tests and dependency scanners. Automated scanners help discover issues but do not validate complex authorization or business logic alone.

## Example security test matrix

| Control | Test design | Secure result |
|---|---|---|
| Authentication | No token/expired token | Protected operation denied |
| Object authorization | User A requests User B synthetic object | Denied without disclosure |
| Property authorization | User submits admin-only field | Field ignored/rejected |
| SQL access | Malformed input | Treated as data; no query change |
| CSRF | Cross-site state-changing attempt | Rejected or not credentialed |
| File upload | Disallowed type/oversized content | Rejected; not executed |
| Rate limit | Repeated benign test requests | Bounded and observable |
| Error handling | Invalid request | No stack trace/secret leakage |

## Deliverables

Architecture and data-flow diagram, threat model, route/role matrix, report with severity and evidence, fixed code/configuration, regression tests, before/after validation and setup instructions. Do not include real user data or disclose exploit details for live systems.
