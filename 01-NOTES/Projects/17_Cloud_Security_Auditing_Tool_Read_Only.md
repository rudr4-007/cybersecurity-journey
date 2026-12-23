# Project: Read-Only Cloud Security Auditing Tool

## Purpose

Create a read-only configuration inventory and misconfiguration reporter for a cloud account/project you control. It should enumerate selected resource metadata through official SDKs and recommend review; it must not modify resources or collect secret values.

## Design

- Use workload identity or a short-lived, least-privileged read-only role.
- Confirm exact account/subscription/project identifier and allowlist it.
- Inventory IAM policies, public storage settings, network exposure, encryption configuration, logging, key policies, security groups/firewall rules and resource tags.
- Normalise resources to a provider-neutral schema.
- Evaluate against versioned policy checks (CIS/NIST/provider baselines).
- Attach source API, collection time, policy version, evidence fields and confidence.
- Export JSON/CSV/Markdown with sensitive IDs redacted as configured.

## Findings

A policy result should include control, observed state, expected state, resource, risk, evidence, false-positive context, remediation and validation query. Do not label a resource “vulnerable” solely because a generic check failed; consider business need and compensating controls.

## Safety and privacy

Never request write permissions, download customer objects or enumerate secret contents. Store no access keys. Protect inventory output because it describes cloud architecture. Use request rate limits and handle API throttling.

## Validation

Use a dedicated test account with dummy resources, known public/private storage examples, restricted/unrestricted sample security rules and logging toggles. Confirm that the tool only reads and that its permissions cannot alter resources.
