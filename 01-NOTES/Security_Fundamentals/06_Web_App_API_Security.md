# Web Application and API Security Foundations

## 1. Start with how web apps work

A browser sends HTTP requests to servers and APIs. Applications commonly include a frontend, backend, database, identity provider, cache, reverse proxy and third-party services. Understand each trust boundary and where user-controlled data flows.

## 2. Vulnerability classes and main defences

- **Injection / SQL injection:** untrusted data changes the meaning of a query/command. Defences: parameterised queries, safe APIs, validation and least-privileged database accounts.
- **Cross-site scripting (XSS):** untrusted content executes as script in another user's browser. Defences: contextual output encoding, safe templating, sanitisation where needed and CSP as defence-in-depth.
- **Cross-site request forgery (CSRF):** a browser is induced to send an authenticated state-changing request. Defences depend on framework/session design, CSRF tokens, SameSite and origin checks.
- **Broken access control / IDOR:** users access actions or objects they should not. Enforce object/function-level authorisation server-side.
- **SSRF:** server-side request functionality is abused to access unintended destinations. Restrict egress, validate destinations after DNS resolution, block sensitive ranges and use allow-lists.
- **Path traversal:** untrusted paths escape intended directories. Canonicalise paths and enforce a safe base directory.
- **Unsafe file upload:** validate content/size, store outside executable web roots, randomise names and scan/transform as appropriate.
- **XXE:** unsafe XML parser settings allow external entity processing. Disable external entities and use safe parsers.
- **Insecure deserialisation:** untrusted serialized data triggers unsafe object creation/code paths. Avoid unsafe formats and validate types/schema.
- **Business logic flaws:** valid features are abused in unintended sequences. Threat-model workflows and enforce server-side invariants.
- **Race conditions:** concurrent operations violate assumptions. Use transactions, locks, idempotency and atomic operations.
- **Request smuggling/cache poisoning:** inconsistent parsing or cache-key behaviour creates security gaps. Learn protocol details and test only in labs.

## 3. API security

Study authentication, object-level/function-level authorisation, property-level authorisation, rate limits, resource consumption, API inventory/versioning, error handling and third-party API trust. GraphQL adds schema, resolver and query-complexity considerations. WebSockets add origin, authentication, authorisation and message-validation needs.

## 4. Burp Suite workflow

Use Burp Community with PortSwigger labs or a local app. Configure the browser proxy, inspect requests/responses, use Repeater for manual variations, compare responses and document evidence. Understand the request; do not run automated tests against unapproved targets.

## 5. OWASP and methodology

Use OWASP Top 10 as an awareness list, not a complete test plan. Follow the OWASP Web Security Testing Guide and API Security project for systematic coverage.

## Resources and labs

- [PortSwigger Web Security Academy](https://portswigger.net/web-security) — free interactive web security labs.
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [OWASP API Security Top 10](https://owasp.org/www-project-api-security/)
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
- [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/)
- [OWASP ZAP](https://www.zaproxy.org/)
