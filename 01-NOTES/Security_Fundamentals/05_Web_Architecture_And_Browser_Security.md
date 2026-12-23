# Web Application Architecture and Browser Security

## Application architecture

A typical web system has a browser/client, CDN/WAF, reverse proxy/load balancer, frontend, API/application service, identity provider, cache, database, object storage and third-party integrations. Each connection is a trust boundary. Server-side components must not trust values simply because they came from the frontend.

## Request flow

The browser resolves DNS, establishes a transport/TLS connection, sends HTTP, receives a response and runs scripts under browser security policy. Reverse proxies may terminate TLS, route paths, add forwarded headers and cache responses. Backend services may make internal calls. SSRF risk arises when attacker-controlled values influence server-side outbound requests.

## Browser origin model

Origin = scheme + host + port. Same-Origin Policy restricts script access across origins. CORS is an opt-in response policy that controls whether browser code can read certain cross-origin responses. CORS does not prevent all requests from being sent and is not API authorization.

## Cookies and browser storage

Cookies are sent with requests according to domain/path/SameSite and other rules. Set Secure, HttpOnly and suitable SameSite. localStorage/sessionStorage are accessible to same-origin JavaScript, which means XSS can expose stored tokens. IndexedDB and service workers introduce additional storage/execution considerations. Clear sensitive state on logout and account switch.

## Browser security controls

- CSP limits resource sources and script execution.
- HSTS requires HTTPS for a domain after policy is learned.
- X-Content-Type-Options prevents MIME sniffing in supported contexts.
- Referrer-Policy controls referrer leakage.
- Permissions-Policy restricts selected browser features.
- Frame-ancestors controls embedding to mitigate clickjacking.
- Subresource Integrity can verify static third-party resources.

## Frontend versus backend validation

Client-side validation is bypassable. Server-side validation must enforce syntax, range, ownership, workflow state and authorization. Hidden controls, disabled buttons and client-side routes do not establish permission.

## DOM security

Dangerous sinks include `innerHTML`, `document.write`, `eval`, string-based timers and dynamic script URLs. Safer approaches use `textContent`, trusted templates, context-specific encoding and reviewed sanitizers for allowed rich HTML. A sanitizer must match the context and be kept updated.

## Authentication and browser flows

Login, logout, MFA, account recovery, OAuth/OIDC redirects and session refresh all need state/nonce/PKCE where appropriate, exact redirect matching, secure cookie settings and reauthentication for sensitive actions. Avoid leaking tokens via URLs, logs, referrers or analytics.

## Caching and intermediaries

CDNs and reverse proxies must key cached responses on the correct dimensions. Private user-specific responses should not be cached as public. Header normalisation and request parsing must be consistent from edge to origin. Misalignment can cause request smuggling, cache poisoning or access-control bypass.

## Modern web application architecture

Understand REST, GraphQL, WebSockets, server-sent events, server-side rendering, single-page applications, microservices and serverless functions. Every interface has authentication, authorization, input validation, resource limits and observability requirements.
