# Using AI Safely in Day-to-Day Cybersecurity Engineering

## Appropriate uses

AI assistants can help explain unfamiliar logs, draft detection queries, summarise advisories, generate synthetic test data, review code for common issues, create documentation, compare configuration, propose threat-model questions and help write incident timelines. They should accelerate reasoning, not replace validation or authority.

## Data classification before use

Never paste credentials, tokens, private keys, customer records, unredacted packet captures, confidential code, unreleased vulnerabilities or client incident evidence into an unapproved AI service. Remove names, hostnames, IPs, account IDs and internal topology where they are not needed. Follow organisational data-handling policy and provider terms.

## Verification rules

- Treat generated commands as untrusted until reviewed.
- Test code in an isolated environment before production.
- Confirm API names, flags, event IDs, CVEs and configuration values against official documentation.
- Re-run queries against actual schemas and sample events.
- Distinguish an AI-generated hypothesis from an observed fact.
- Check for hallucinated links, outdated tool syntax and fabricated CVE details.
- Require human approval for containment, account disablement, firewall changes or other high-impact actions.

## Defensive workflow examples

**Log analysis:** provide a redacted event schema and a few synthetic events; ask for candidate fields and hypotheses; write the query; validate against representative data; measure false positives.

**Code review:** provide a small non-confidential function; ask for trust boundaries and threat classes; manually inspect data flow; add regression tests; run SAST and unit tests.

**Threat modelling:** describe components, roles and flows without secrets; ask for threats and mitigations; compare to your own model; record accepted residual risks and owners.

**Incident summary:** use only approved redacted evidence; preserve source timestamps; keep direct quotations and observed facts separate from inference; have incident commander validate conclusions.

## Risks of AI assistance

Hallucinations, overconfidence, prompt injection in retrieved content, data leakage, insecure generated code, bias, stale information, dependency hallucination, license issues and automation bias. AI-generated code may contain injection, broken authorization or secret handling defects.

## Human accountability

The analyst/engineer remains responsible for scope, safety, evidence, decisions, remediation and communication. Do not let an agent run tools against external systems or perform destructive changes without explicit policy, constraints and human approval. Log AI-assisted decisions when required by governance.
