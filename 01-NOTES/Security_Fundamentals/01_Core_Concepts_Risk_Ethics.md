# Cybersecurity Core Concepts, Risk and Professional Ethics

## 1. What cybersecurity protects

Cybersecurity protects confidentiality, integrity and availability of information and systems. It includes people, processes, technology, physical controls and governance.

### CIA triad
- **Confidentiality:** only authorised people/systems can access information.
- **Integrity:** information and systems remain accurate and are changed only in authorised ways.
- **Availability:** systems and information are accessible when needed.

Other properties include authenticity, accountability, non-repudiation, privacy and resilience.

## 2. Key terms

- **Asset:** something valuable to an organisation.
- **Threat:** a potential cause of harm.
- **Vulnerability:** a weakness that could be exploited.
- **Exploit:** a method that takes advantage of a vulnerability.
- **Risk:** likelihood and impact considered in context.
- **Control:** a safeguard that reduces risk.
- **Attack surface:** reachable/exposed points where an adversary may interact with a system.
- **IOC:** indicator of compromise, such as a suspicious hash/domain/IP.
- **TTP:** tactics, techniques and procedures describing adversary behaviour.

## 3. Risk assessment

1. Identify assets and business impact.
2. Identify threats and weaknesses.
3. Estimate likelihood and impact.
4. Prioritise based on risk tolerance.
5. Select controls (mitigate, transfer, avoid or accept).
6. Assign owners and review residual risk.

CVSS is a vulnerability severity scoring framework; it is not the same as organisation-specific risk. Context, exposure, exploitability, business impact and compensating controls matter.

## 4. Security principles

Least privilege; defence in depth; secure defaults; separation of duties; minimise attack surface; fail securely; zero trust/continuous verification; privacy by design; resilience and tested recovery.

## 5. Related activities

- Vulnerability assessment: identifies/prioritises potential weaknesses.
- Penetration test: authorised, scoped testing to validate security impact.
- Red team: objective-driven adversary simulation with agreed safety limits.
- Blue team: defence, detection, response and hardening.
- Purple team: collaboration to improve offensive simulation and defensive detection.
- Security research: systematic investigation and responsible disclosure.

## 6. Legal and ethical boundary

Get explicit written authorisation before testing. Define systems, dates, methods, rate limits, data handling, emergency contacts and stop conditions. Do not test a college, employer, public website, neighbour's Wi-Fi or another person's account without permission. A disclosure policy or bug bounty authorises only the exact scope/rules it states.

Use training platforms and intentionally vulnerable VMs. Preserve confidentiality and evidence. Do not access or extract data beyond what is needed to demonstrate an issue.

## 7. Frameworks

- NIST Cybersecurity Framework (CSF) 2.0.
- CIS Critical Security Controls.
- ISO/IEC 27001 at a conceptual level.
- MITRE ATT&CK for adversary behaviour.
- OWASP for application security.

## Resources

- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework)
- [CIS Critical Security Controls](https://www.cisecurity.org/controls)
- [MITRE ATT&CK](https://attack.mitre.org/)
- [OWASP](https://owasp.org/)
- [NIST NICE Workforce Framework](https://www.nist.gov/itl/applied-cybersecurity/nice/nice-framework-resource-center)
