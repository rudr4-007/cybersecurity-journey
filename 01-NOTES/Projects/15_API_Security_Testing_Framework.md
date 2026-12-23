# Project: API Security Testing Framework for Owned Applications

## Purpose

Build a repeatable test harness for an API you own or a local intentionally vulnerable app. The framework checks documented security properties and records evidence; it must not brute-force credentials or test arbitrary APIs.

## Inputs

A target base URL restricted to localhost/test domains, OpenAPI specification, synthetic test accounts/roles, request templates, test-data ownership and allowed routes. The tool should fail closed if the target is outside the allowlist.

## Test modules

- Transport/TLS and security headers.
- Authentication absent, invalid, expired and wrong audience.
- Role/tenant matrix for each endpoint.
- Object-level authorization using two synthetic users.
- Property allowlist/mass assignment checks.
- HTTP method and content-type validation.
- Error response and sensitive-field exposure.
- Rate-limit behaviour using a low, safe request count.
- Pagination and maximum page size.
- CORS policy review.
- Webhook signature verification on local fixture events.

## Architecture

Parse OpenAPI, build endpoint cases, load role-specific local test credentials from a secret store, send requests with bounded timeout, compare expected status/schema/security properties and render JSON/HTML reports. Separate test logic from request transport and output.

## Safety controls

Only synthetic data; low rate; no destructive operations unless a resettable test fixture exists; no password guessing; no data exfiltration; no arbitrary URL following; and no use against third-party services. Redact tokens and cookies from test reports.

## Quality criteria

Every check must identify the expected behaviour, evidence, limitations and false-positive risk. Do not declare an API vulnerable from status code alone. Validate access-control findings with owner-approved test objects and avoid reading unrelated user data.
