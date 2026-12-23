# HTTP, HTTPS, TLS, Cookies, Caching and Web Transport

## HTTP message model

HTTP is an application protocol using requests and responses. A request has a method, target, version/protocol framing, headers and optional body. A response has status, headers and optional body. HTTP semantics are defined independently of one transport implementation.

Common methods:
- `GET`: retrieve a representation; intended to be safe and idempotent.
- `HEAD`: like GET without response content.
- `POST`: submit data or trigger processing; not generally idempotent.
- `PUT`: create/replace a resource at a known URI; intended to be idempotent.
- `PATCH`: partial modification; semantics depend on the patch format.
- `DELETE`: request deletion; intended to be idempotent in semantics.
- `OPTIONS`: discover communication options; often used in CORS preflight.
- `CONNECT`: establish a tunnel, often through a proxy.

Important response families: 1xx informational; 2xx success; 3xx redirection; 4xx client/request error; 5xx server error. Common codes include 200, 201, 204, 301, 302, 304, 400, 401, 403, 404, 405, 409, 413, 429, 500, 502, 503 and 504.

Headers communicate content type, caching, authentication, origin, compression, request metadata and security policy. `Content-Type` declares media type; `Content-Length` is length when applicable; `Host` identifies authority in HTTP/1.1; `Authorization` carries credentials; `Set-Cookie` sets browser cookies; `Cache-Control` controls caching; `Location` identifies redirect targets.

## HTTP versions

- HTTP/1.1 commonly uses a persistent TCP connection and textual message framing.
- HTTP/2 uses binary frames, multiplexed streams and header compression over a connection; application semantics remain HTTP.
- HTTP/3 maps HTTP onto QUIC over UDP, providing stream multiplexing and integrated TLS 1.3. UDP/443 often carries HTTP/3.

Different versions and intermediaries can parse message boundaries differently. This matters for request smuggling and cache confusion. Keep reverse proxies, gateways and application servers consistently configured and patched.

## TLS

TLS provides confidentiality, integrity and server authentication when certificate validation succeeds. TLS 1.3 uses authenticated key exchange and modern cipher suites. A simplified handshake negotiates protocol parameters, authenticates the server with a certificate, derives traffic keys and then protects application records. Actual handshake messages vary with resumption and extensions.

X.509 certificates bind a public key to a subject/identity through a CA signature. Clients validate the chain, validity period, hostname/SAN, key usage and trust anchor. Certificate pinning has operational risks and is not a universal replacement for normal validation. Certificate Transparency helps expose publicly trusted certificate issuance.

Never disable certificate validation to “fix” TLS errors in production. Investigate expiry, hostname mismatch, trust chain, system clock, intercepting proxy and server configuration.

Useful commands:

```bash
curl -I https://example.com
curl -v https://example.com
openssl s_client -connect example.com:443 -servername example.com -showcerts
```

## Cookies and sessions

Cookies are browser-managed name/value data sent according to scope and attributes. Important attributes:
- `Secure`: send only over secure transport.
- `HttpOnly`: restrict access through browser script APIs.
- `SameSite=Strict|Lax|None`: influences cross-site sending; `None` requires `Secure` in modern browsers.
- `Domain` and `Path`: define scope; avoid broad scope where possible.
- `Expires`/`Max-Age`: lifetime.

A session identifier is a bearer credential. Rotate it at login and privilege changes, expire it on logout/inactivity, avoid putting it in URLs, protect it against XSS/CSRF, and do not treat client-side state as authoritative.

## CORS and browser origin rules

An origin is scheme + host + port. Same-Origin Policy restricts cross-origin script access. CORS is a server-controlled mechanism for allowing selected origins to read responses. It is not an authentication mechanism. Avoid reflecting arbitrary `Origin` values with credentials; use exact allowlists. Preflight requests use OPTIONS and communicate allowed methods/headers.

## Caching

Shared caches can store responses across users if headers and keys are incorrect. Understand `Cache-Control`, `Vary`, `ETag`, `Last-Modified`, `Age` and revalidation. Sensitive personalised content should not be accidentally cached by shared proxies. Cache poisoning occurs when unkeyed or inconsistently interpreted input influences a cached response.

## Security headers

Consider Content-Security-Policy, Strict-Transport-Security, X-Content-Type-Options, Referrer-Policy, Permissions-Policy and frame-ancestors in CSP. Headers must reflect an application threat model; they do not repair insecure server-side authorization or output handling.
