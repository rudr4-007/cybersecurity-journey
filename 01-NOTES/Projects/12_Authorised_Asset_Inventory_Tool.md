# Project: Authorised Domain and Asset Inventory Tool

## Purpose

Create an inventory helper for domains and IP ranges your organisation owns or has explicitly authorised you to assess. Prefer passive record aggregation first. Do not discover or scan arbitrary public targets.

## Inputs

Explicit allowlisted root domains, known subdomains, IP ranges, asset owners and exclusions. Store scope in a config file with approval date, owner, expiry and permitted methods. Fail closed when a target is not in scope.

## Capabilities

- Resolve approved DNS records.
- Record CNAME chain, A/AAAA, MX, NS, TXT and CAA where relevant.
- Import results from approved Amass/Subfinder/httpx runs.
- Normalise names, remove duplicates and record first/last seen.
- Validate IP addresses and classify special ranges.
- Attach owner, environment, criticality, source and confidence.
- Export CSV/JSON and stale-record report.

## Safety controls

No broad port scan by default. If active service checks are explicitly allowed, require target confirmation, rate limit, timeout and clear stop behaviour. Respect provider terms and API limits. Avoid personal data. Do not crawl or brute-force subdomain permutations without explicit approval.

## Quality

Record tool versions, source date and provenance. A discovered hostname may be stale, third-party hosted or out of scope. Human ownership validation is required before testing.
