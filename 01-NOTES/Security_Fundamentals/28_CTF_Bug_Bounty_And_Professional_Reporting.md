# CTF Practice, Bug Bounty Boundaries and Professional Security Reporting

## CTF categories

- Web: HTTP, browser, authentication, access control and injection concepts.
- Pwn/binary: C, memory safety, assembly and mitigations.
- Reverse engineering: executable formats, disassembly and program logic.
- Forensics: disk, memory, logs, packets and artefact analysis.
- Crypto: primitives, encodings, protocol misuse and mathematical challenges.
- OSINT: public-data reasoning within challenge rules.
- Misc: scripting, steganography, networking and logic puzzles.

CTFs provide intentionally scoped challenge environments. Read each event's rules; do not pivot to public infrastructure or participants' systems.

## Practice platforms

OverTheWire Bandit, picoCTF/CyLab Security Academy, PortSwigger Web Security Academy, HTB Academy, TryHackMe, Root-Me, CryptoHack, pwn.college, ROP Emporium, Exploit Education, VulnHub and CTFtime provide different types of learning. Free tiers and access change; check current terms. Some platforms have paid paths, hosted machines or premium content.

## Write-ups

A useful challenge write-up explains the concept, observations, reasoning and defensive lesson. Avoid publishing active challenge flags, spoilers or prohibited material before event rules permit. Keep notes in a private repository until the event's disclosure rules allow publication.

## Bug bounty versus CTF

A CTF target is a deliberately designed environment. A bug-bounty target is a real service governed by programme rules. Scope, safe harbour, prohibited testing, rate limits, data-handling and disclosure differ. Never transfer CTF methods to arbitrary production systems.

## Report quality

A professional report has:
- Clear title and severity rationale.
- Affected asset, endpoint, version and environment.
- Preconditions and required privileges.
- Concise reproduction using minimum safe steps.
- Evidence with secrets and personal data redacted.
- Security impact and realistic threat scenario.
- Root cause and recommended fix.
- Regression/retest guidance.
- References and disclosure timeline where relevant.

## CVSS versus business severity

Use CVSS to communicate technical severity when appropriate, but explain asset criticality, exposure, blast radius, user interaction, data classification and compensating controls. Do not inflate claims. A report that is accurate and fixable is more useful than dramatic wording.

## Portfolio evidence

A strong repository shows source, setup, tests, architecture diagram, threat model, safe sample data, usage, limitations, security considerations and remediation. Do not publish credentials, private keys, cloud account IDs when sensitive, client data, live exploit targets or proprietary screenshots. Use `.gitignore`, secret scanning and pre-publication review.
