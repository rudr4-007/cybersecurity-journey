# Security Principles, Risk, Threat Modelling and Governance

## CIA triad and beyond

- Confidentiality: prevent unauthorised disclosure.
- Integrity: prevent/detect unauthorised alteration and preserve correctness.
- Availability: keep systems usable when needed.

Additional properties include authenticity, accountability, non-repudiation, privacy, safety and resilience. Security objectives must be tied to business impact and system context.

## Core terms

An **asset** has value; a **threat actor** may cause harm; a **threat** is a potential cause of harm; a **vulnerability** is a weakness; an **exploit** is a method that uses a weakness; **risk** combines likelihood and impact under a defined model; a **control** reduces likelihood/impact or improves detection/recovery; **residual risk** remains after controls.

A vulnerability is not automatically exploitable, and an exploit is not automatically high impact. Evaluate attacker prerequisites, exposure, privileges, compensating controls, business criticality and evidence.

## Security principles

- Least privilege: grant only required access and duration.
- Need to know: restrict data access by role/task.
- Separation of duties: split sensitive operations.
- Defence in depth: layered preventive, detective and recovery controls.
- Secure defaults: deny unless allowed.
- Fail securely: errors should not grant unintended access.
- Complete mediation: validate every protected access.
- Minimise attack surface: remove unnecessary interfaces/services.
- Open design: do not rely on secrecy of design.
- Zero trust: authenticate/authorise explicitly and continuously based on context.

## Threat modelling

Threat modelling identifies assets, actors, boundaries, entry points, data flows, trust assumptions, threats and mitigations before or during design. A practical sequence:

1. Define system purpose and architecture.
2. Identify assets, sensitive data and security objectives.
3. Draw components, data flows and trust boundaries.
4. List entry points, privileges and dependencies.
5. Enumerate threats using STRIDE or another method.
6. Rate severity using impact, likelihood and exploitability context.
7. Select controls and owners.
8. Validate mitigations and revisit after changes.

STRIDE categories: Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service and Elevation of Privilege. PASTA, attack trees, misuse cases and privacy threat modelling provide other lenses. No model captures every risk; update it when architecture changes.

## Security controls

Controls may be administrative, technical or physical; preventive, detective, corrective, deterrent or compensating. Examples include MFA, network segmentation, code review, backups, logging, access approvals, encryption, secure facility access and incident response.

## Governance and frameworks

NIST CSF provides a risk-management framework organised around Govern, Identify, Protect, Detect, Respond and Recover. CIS Controls provide prioritised safeguards. ISO/IEC 27001 defines an information security management system. SOC 2 is an attestation framework around trust-services criteria, not a technical security certification. PCI DSS applies to entities in payment-card scope. Choose frameworks based on risk, regulation and customer commitments.

## Risk scoring caution

Qualitative risk matrices are useful for prioritisation but can imply false precision. CVSS measures technical vulnerability severity; it is not a complete business risk score. Add asset criticality, exposure, exploit availability, active exploitation, business impact and compensating controls.

## Ethics and law

Security testing requires valid, explicit permission and scoped rules. Obtain written authorisation, identify approved targets and methods, define rate limits, data handling and emergency contacts. Preserve confidentiality, avoid unnecessary data access and stop when scope is unclear. Follow applicable law, contracts and coordinated vulnerability disclosure rules.
