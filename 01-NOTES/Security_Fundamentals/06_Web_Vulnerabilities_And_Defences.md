# Web Application Vulnerabilities: Root Causes, Impact and Defences

This note focuses on understanding and prevention. Validate vulnerabilities only in deliberately vulnerable applications or explicitly authorised environments. Avoid testing real users, extracting data or causing destructive effects.

## Injection

Injection occurs when untrusted input is interpreted as part of a command, query, template or expression. Families include SQL/NoSQL injection, OS command injection, LDAP injection, XPath injection, template injection and header injection.

**Root cause:** code mixes data and instructions. **Defence:** parameterised APIs, safe structured builders, allowlisted identifiers, context-aware output encoding, least privilege, safe parser settings and avoidance of shell evaluation. Input validation alone is not a complete substitute for separation of code and data.

## SQL injection

Unsafe SQL construction lets input alter query structure. Impacts can include authentication bypass, data exposure/modification and in some configurations further system compromise. Use prepared statements, least-privilege DB accounts, safe stored procedures, generic errors and tests. Do not concatenate untrusted values into SQL.

## Cross-site scripting (XSS)

- Reflected: input is returned in a response and executed in the browser.
- Stored: payload persists and is later rendered to users.
- DOM-based: client-side code moves untrusted data into a dangerous sink.

Defences: context-aware output encoding, safe DOM APIs, sanitisation for intentional HTML, CSP, trusted types where supported, secure cookie settings and avoiding dangerous sinks. HttpOnly helps protect cookies but does not prevent all actions an XSS payload can perform.

## CSRF

Cross-Site Request Forgery abuses a browser's ambient credentials to submit unwanted actions. Use anti-CSRF tokens, SameSite cookies, origin/referer validation as defence in depth, reauthentication for sensitive operations and avoid state changes on GET. CORS is not a general CSRF defence.

## SSRF

Server-Side Request Forgery occurs when a server fetches attacker-influenced destinations. It can expose internal services or cloud metadata if egress and trust boundaries are weak. Defences: allowlist destinations, resolve and validate IPs after DNS, block private/link-local/loopback/metadata ranges as appropriate, revalidate redirects, constrain schemes/ports, use egress firewalls, isolate metadata access and avoid passing arbitrary URLs to fetchers.

## XXE

XML External Entity flaws arise when XML parsers process external entities or DTDs unsafely. Disable external entity resolution and DTD processing where not needed, use safe parser configurations, limit size/depth and avoid unnecessary XML. JSON is not automatically safe if the application later performs unsafe processing.

## Broken access control and IDOR

Insecure Direct Object Reference is a common form of broken object-level authorization: a user changes an identifier and accesses another user's resource. The fix is server-side authorization using authenticated subject, resource owner/tenant and action. Random IDs make guessing harder but do not replace permission checks.

## Authentication and session weaknesses

Risks include weak credential policy, credential stuffing, poor reset flows, MFA bypass, session fixation, missing logout invalidation, long-lived tokens, exposed bearer tokens and inconsistent MFA on sensitive actions. Use MFA, rate limits, breached-password screening, secure recovery and session lifecycle management.

## File upload

Validate file purpose, size, content and type; do not trust extensions or client MIME type. Store outside executable web roots, rename server-side, scan where appropriate, restrict retrieval content type, disable execution and use separate storage permissions. Consider decompression/archive bombs and polyglot files.

## Path traversal

Attackers attempt to escape an intended directory using path separators, encoding or symlinks. Resolve canonical paths, ensure the final path remains under an approved root, use file IDs rather than arbitrary paths, and defend against symlink/TOCTOU races. Do not rely only on stripping `../` text.

## Deserialization

Unsafe deserialization can instantiate unexpected objects, invoke methods or execute code depending on format/runtime. Prefer simple data formats with schema validation, reject unexpected types, authenticate serialized content and never `pickle.loads()` untrusted bytes.

## Business logic and race conditions

Abuse may involve workflow skipping, price/quantity manipulation, duplicate redemption, role transitions, negative quantities, race conditions and inconsistent state. Model invariants, validate on the server, use transactions/unique constraints/idempotency keys and recheck authorization at commit time.

## Advanced HTTP issues

Request smuggling occurs when intermediaries disagree on message framing. Cache poisoning exploits cache-key/response inconsistencies. Response splitting manipulates headers. Mitigate through consistent parsers, patched proxies/servers, normalisation, safe header construction, cache policy and regression tests. These issues require careful lab-only validation because malformed requests can disrupt shared services.

## Risk and reporting

Document preconditions, affected route/component, impact, minimal evidence, affected users/tenants, root cause, remediation and retest. Avoid collecting unnecessary personal data or demonstrating impact through destructive actions.
