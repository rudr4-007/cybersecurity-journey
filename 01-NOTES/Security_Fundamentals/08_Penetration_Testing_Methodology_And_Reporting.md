# Penetration Testing Methodology, Rules of Engagement and Reporting

## Assessment types

- Vulnerability assessment: identifies and prioritises potential weaknesses, often broad and repeated.
- Penetration test: validates exploitability and impact within a defined scope, using controlled methods.
- Red team: objective-based adversary simulation that assesses people, process, technology and detection.
- Purple team: collaborative activity using attack simulations and defensive feedback to improve detection/control coverage.
- Security review: architecture, configuration, source code, process or control assessment without necessarily attempting exploitation.

## Rules of engagement

A written authorisation should define legal entity, named owners, domains/IPs/accounts/apps, excluded systems, test windows, allowed methods, prohibited methods, rate limits, data handling, evidence retention, incident escalation, emergency stop, third-party dependencies and report recipients. Confirm scope before every test. Never assume a subsidiary, vendor, cloud service or CDN is included.

## Methodology

1. Planning: objectives, authorisation, risk, contacts and scope.
2. Reconnaissance: collect permitted passive information.
3. Enumeration: identify assets, ports, services, versions and trust relationships.
4. Vulnerability analysis: compare evidence with known weakness patterns and configuration standards.
5. Validation: safely reproduce the minimum necessary proof in scope.
6. Impact assessment: identify affected data/actions/tenants without unnecessary exfiltration.
7. Post-validation: perform only agreed checks; do not persist or move laterally unless expressly authorised.
8. Cleanup: remove test artefacts and revoke temporary credentials as agreed.
9. Reporting: evidence, risk, root cause, remediation and retest.

## Evidence quality

Capture timestamp/time zone, target identifier, tool/version, exact test context, request/response or command output, account privilege, preconditions and impact. Redact secrets and personal data. Preserve originals securely and keep a hash if evidence integrity matters. Distinguish direct observation from inference.

## Severity and prioritisation

Consider technical impact, exploitability, privileges required, user interaction, network exposure, data sensitivity, asset importance, exploit availability, active exploitation and compensating controls. CVSS helps describe technical severity but does not replace business risk analysis.

## Report structure

- Executive summary: scope, overall posture and business-level risks.
- Scope and methodology: included/excluded assets, dates, limitations.
- Findings: title, severity, affected asset, description, preconditions, evidence, impact, root cause, remediation and references.
- Positive controls: effective protections observed.
- Prioritised remediation plan and retest results.
- Appendices: tool versions, test accounts, evidence hashes and glossary.

## Writing a finding

A clear finding answers: What is wrong? Where? Under what conditions? What can a realistic attacker do? What evidence supports it? Why did it happen? How should it be fixed? How can the fix be validated? Avoid sensational statements and unsupported worst-case claims.

## Retesting

Retest the exact vulnerable path and adjacent cases. Confirm the fix works for expected users and does not break valid workflows. Check that no alternate endpoint or API version remains vulnerable. Record fixed, partially fixed, not fixed, risk accepted or unable to retest.

## Professional conduct

Minimise access, preserve confidentiality, communicate unexpected impact immediately, stop if sensitive production data appears outside scope, and follow coordinated disclosure. A test tool's output is not a finding until validated.
