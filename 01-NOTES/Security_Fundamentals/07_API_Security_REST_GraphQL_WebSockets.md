# API Security: REST, GraphQL, WebSockets and Service-to-Service Identity

## API attack surface

An API exposes operations, resources, schemas, identities and business workflows. Inventory routes, methods, versions, content types, authentication modes, scopes, rate limits and data classification. Shadow/deprecated APIs often remain reachable after frontend removal.

## OWASP API Security risk themes

Important API failure classes include broken object-level authorization (BOLA), broken authentication, broken object property-level authorization, unrestricted resource consumption, broken function-level authorization, sensitive business-flow abuse, SSRF, security misconfiguration, improper inventory management and unsafe consumption of third-party APIs. Treat the OWASP API Security Top 10 as a taxonomy, not a complete test plan.

## Object/property/function authorization

Every request must check whether the authenticated subject may perform the action on the specific object and fields. Prevent mass assignment by allowlisting accepted fields and separating input/output models. Do not return internal fields simply because the database object contains them. Enforce tenant isolation at every query and transaction.

## Rate limiting and resource controls

Apply per-user, per-token, per-IP and per-resource limits as appropriate. Bound request size, batch counts, GraphQL depth/complexity, file sizes, pagination and concurrent operations. Use quotas and backpressure. Rate limiting is not the only defence against business abuse.

## REST API design

Use stable resource semantics, proper HTTP method/status meanings, input schemas, explicit versioning, pagination and idempotency. Use PATCH carefully, validate allowed content types, define CORS narrowly and avoid leaking stack traces. Use correlation IDs for debugging but do not trust client-supplied IDs as identity.

## GraphQL

GraphQL uses schema types, queries, mutations and subscriptions. Security risks include excessive query depth/complexity, resolver-level authorization gaps, introspection exposure where it reveals sensitive schema details, field-level overexposure, batching abuse and expensive nested relationships. Apply authorization in resolvers/data-access layers, query cost limits, depth limits, timeouts, persisted operations where suitable and rate controls. Hiding introspection alone does not secure an API.

## WebSockets

WebSockets begin with an HTTP Upgrade handshake and maintain a bidirectional connection. Validate Origin where browser clients are involved, authenticate connection and messages, re-check authorization for sensitive operations, enforce message size/rate, handle session expiry and log connection lifecycle. Do not assume a successful handshake authorizes every later message.

## OAuth scopes and service identity

Use least-privilege scopes/audiences, short-lived tokens, client authentication appropriate to the application type and safe token storage. For service-to-service communication, consider workload identity, mTLS or provider-managed identities rather than shared static API keys. Rotate/revoke credentials and monitor unusual token use.

## API test design

Test unauthenticated and authenticated access; low/high privilege; two users/tenants; object ID changes; property overposting; method changes; content-type confusion; pagination; rate limits; error responses; CORS; token expiry; refresh; replay; webhook signature validation; and third-party API trust. Use synthetic data and approved scope.

## Webhooks

Verify message signatures over the exact raw body, timestamp and replay window. Use secret rotation, idempotency and safe retry behaviour. Do not trust source IP alone. Avoid processing events before signature verification.
