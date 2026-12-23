# HTTP, HTTPS, TLS and Browser Security Basics

## 1. HTTP request/response model

A client sends a request to a server; the server returns a response. HTTP is an application-layer protocol. HTTPS is HTTP protected by TLS.

```http
GET /docs HTTP/1.1
Host: example.com
Accept: text/html
User-Agent: ExampleClient/1.0
```

A response contains a status line, headers and optionally a body.

## 2. Methods

- `GET`: retrieve a representation; should not change server state.
- `POST`: submit data or request processing.
- `PUT`: create/replace a resource at a known URI (semantics depend on API design).
- `PATCH`: partial update.
- `DELETE`: remove a resource.
- `HEAD`: response headers without the usual response body.
- `OPTIONS`: describe communication options; often used for CORS preflight.

Safe and idempotent are HTTP semantics, not automatic security guarantees.

## 3. Status codes

- 1xx informational.
- 2xx success (`200`, `201`, `204`).
- 3xx redirection (`301`, `302`, `304`).
- 4xx client/request errors (`400`, `401`, `403`, `404`, `405`, `429`).
- 5xx server errors (`500`, `502`, `503`, `504`).

`401` generally means authentication is required/invalid; `403` means the server refuses the request. Implementations sometimes vary these to avoid information disclosure.

## 4. Headers and cookies

Headers carry metadata such as content type, cache policy, authentication, origin and security controls. Cookies are small values stored by browsers and sent to matching sites under defined rules.

Cookie attributes:
- `Secure`: send only over secure transport.
- `HttpOnly`: restrict access through browser JavaScript.
- `SameSite`: controls cross-site cookie sending behaviour.
- `Domain` and `Path`: limit matching scope.
- `Max-Age` / `Expires`: lifetime.

## 5. TLS and certificates

TLS provides confidentiality, integrity and server (and sometimes client) authentication. During a TLS handshake, peers negotiate parameters, validate certificates as applicable and establish traffic keys. Modern TLS uses ephemeral key exchange for forward secrecy when configured appropriately. A certificate binds a public key to an identity under a CA trust model. Investigate expiry, name mismatch and untrusted issuer errors; do not bypass certificate validation.

## 6. Browser security concepts

- Same-Origin Policy: restricts certain cross-origin interactions.
- CORS: server-controlled mechanism for relaxing selected cross-origin reads.
- CSP: controls sources of executable/content resources.
- HSTS: instructs browsers to use HTTPS for a site.
- Cache controls: influence storage/reuse of responses.
- Referrer Policy: controls referrer information sent by browsers.

CORS is not an authentication system. Hiding a URL or relying on front-end validation is not access control.

## 7. HTTP versions

HTTP/1.1 commonly uses textual messages and persistent connections; HTTP/2 multiplexes streams over a connection and compresses headers; HTTP/3 uses QUIC over UDP. Application semantics remain broadly familiar, but packet analysis differs.

## Resources

- [MDN HTTP Overview](https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview)
- [MDN HTTP headers](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers)
- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
- [RFC 8446 — TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446)
- [Cloudflare Learning Center — TLS](https://www.cloudflare.com/learning/ssl/what-is-tls/)
