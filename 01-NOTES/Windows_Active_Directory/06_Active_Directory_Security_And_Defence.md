# Active Directory Security, Attack-Path Risk and Hardening

## Why AD is high value

AD centralises identity and access across users, computers, applications and servers. Compromise of privileged directory control can allow broad access to enterprise resources. Treat domain controllers, identity sync systems, certificate authorities, backup systems and privileged access management as high-trust assets.

## Common misconfiguration categories

- Excessive membership in Domain Admins, Enterprise Admins, Schema Admins or local Administrators.
- Stale accounts, weak passwords, shared admin credentials and service accounts with interactive login.
- Excessive ACL rights on users, groups, OUs, GPOs or computer objects.
- Weak service-account password lifecycle or unmanaged SPNs.
- Unconstrained or unnecessary delegation.
- Legacy NTLM, unsigned LDAP/SMB or weak protocol settings.
- GPOs writable by users who should not control security policy.
- Poor tiering, admin logon to ordinary workstations and exposed credential material.
- Weak certificate template/PKI configuration in AD CS.
- Unrestricted replication rights or backup privileges.

## Attack paths as a graph

An attack-path graph models principals, groups, computers, sessions, ACLs, local admin relationships, trusts, service accounts and permissions. A path is a sequence of relationships that could enable access escalation. Graph paths are hypotheses that require validation: data can be stale, permissions may be environment-dependent and mitigations may change impact.

BloodHound Community Edition can visualise AD relationships from collected directory data. Collection itself is sensitive: it can expose identity topology and should be approved, protected and deleted according to engagement rules. Defenders can use graph results to prioritise removal of high-risk edges.

## Red/blue perspective (safe summary)

Red-team assessments validate whether permitted identity relationships allow unintended privilege. Blue-team investigations look for unusual authentication, privilege changes, directory replication access, suspicious service-ticket patterns, remote administration, endpoint process chains and GPO/ACL modifications. Do not attempt credential theft, persistence or lateral movement outside isolated ranges and explicit rules of engagement.

## Hardening controls

- Use tiered administration and dedicated admin accounts/workstations.
- Enforce phishing-resistant MFA for privileged cloud/remote access and strong authentication paths.
- Remove standing privilege; use time-bound elevation and approvals.
- Deploy Windows LAPS for local administrator password management.
- Prefer gMSA for services; rotate legacy credentials.
- Reduce NTLM and legacy protocols in controlled stages.
- Require SMB signing/encryption where appropriate; harden LDAP signing/channel binding.
- Restrict delegation and review SPNs.
- Apply least privilege to AD ACLs, GPOs, OUs and certificate templates.
- Protect DCs, backups, identity sync and PKI; segment management traffic.
- Enable suitable audit policy and forward logs to protected central storage.
- Test system-state backups and forest recovery procedures.

## Monitoring use cases

Monitor privileged group membership changes, unusual account creation, password resets outside process, new SPNs, delegation changes, GPO modifications, DCSync-like directory replication rights changes, unusual Kerberos ticket anomalies, NTLM spikes, DC logons from workstations, anomalous LDAP searches, remote service creation and abnormal administrative tools.

## Assessment evidence

Document object/ACL names, effective rights, group membership, path relationships, timestamp, source system and validation steps. Redact usernames/domains where required. Pair every issue with business impact and an actionable remediation; retest after ACL/GPO/identity changes.
