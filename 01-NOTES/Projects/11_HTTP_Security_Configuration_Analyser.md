# Project: HTTP Security Configuration Analyser

## Purpose

Inspect HTTP response headers and TLS certificate metadata for an owned/local service and generate a configuration report. The tool is an analyser, not an exploit scanner.

## Data collected

Status code, redirect chain (bounded), server header (if present), Strict-Transport-Security, Content-Security-Policy, X-Content-Type-Options, Referrer-Policy, Permissions-Policy, frame-ancestors/X-Frame-Options, cookie flags, cache headers, certificate issuer/subject/SAN/expiry and negotiated TLS information where available.

## Design requirements

Use a configurable target allowlist, default to loopback for demos, enforce timeout, limit redirects and response size, validate TLS, avoid sending credentials and redact query strings. Do not follow redirects to private/internal destinations unless explicitly authorised; protect against SSRF in the analyser itself.

## Interpretation

Headers are context-dependent. A missing header is not automatically a vulnerability; a strong CSP may break application behaviour if misconfigured. HSTS applies to browser handling after policy learned; it does not encrypt HTTP by itself. Cookie security depends on application session design.

## Output

Provide observed value, recommended configuration, impact, rationale and verification status. Avoid a simplistic numeric “security grade” without threat-model context.
