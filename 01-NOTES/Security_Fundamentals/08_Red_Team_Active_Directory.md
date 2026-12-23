# Red Teaming and Active Directory Fundamentals

## 1. Pen test vs red team

A penetration test evaluates a defined technical scope and reports validated weaknesses. A red-team engagement is objective-driven and simulates adversary behaviour against agreed objectives, controls and rules of engagement. Red-team work must be coordinated and authorised; stealth is not a goal outside an approved exercise.

## 2. MITRE ATT&CK

ATT&CK provides a common language for adversary tactics (why) and techniques (how). Learn the Enterprise matrix, tactic/technique IDs, data sources, detection ideas and mitigation mappings. ATT&CK is not a step-by-step attack recipe and does not prescribe one sequence.

## 3. Active Directory concepts

Active Directory Domain Services (AD DS) provides directory and identity services in many Windows environments.

- Domain: administrative/security boundary for directory objects.
- Domain controller: server hosting AD DS services.
- Users, groups, computers and service accounts: directory objects.
- Organizational Units (OUs): organise objects and apply delegated administration/policies.
- Group Policy: central configuration management.
- LDAP: directory query/access protocol.
- Kerberos: ticket-based authentication.
- NTLM: legacy challenge-response authentication still found in some environments.
- Trusts: relationships between domains/forests.
- SPNs: identify service instances for Kerberos.
- Delegation: allows services to act on behalf of users under specific controls.

## 4. Security assessment themes

Study excessive permissions, stale accounts, weak service-account practices, insecure delegation, unsafe Group Policy, exposed credentials, poor admin tiering, weak monitoring and inadequate segmentation. Learn to audit permissions and identify attack paths in a deliberately vulnerable AD lab. Do not test real enterprise domains without written approval.

## 5. Tools to understand

- BloodHound CE: visualises relationships and potential attack paths.
- Impacket: Python collection of network protocol tools/libraries.
- PowerView: PowerShell enumeration functions; study in a lab.
- Rubeus: Kerberos interaction/analysis tool; study in a lab.
- NetExec: network service assessment framework; authorised scope only.

Focus on protocol behaviour, permissions and defensive fixes, not copying commands from attack walkthroughs.

## 6. Defensive counterparts

Enable appropriate Windows auditing, monitor authentication and service-account activity, restrict privileged groups, use managed service accounts where suitable, enforce MFA for remote access, protect domain controllers, deploy endpoint monitoring and review AD configuration regularly.

## Resources

- [Microsoft Learn — Active Directory Domain Services](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/)
- [Microsoft Kerberos overview](https://learn.microsoft.com/en-us/windows-server/security/kerberos/kerberos-authentication-overview)
- [MITRE ATT&CK Enterprise](https://attack.mitre.org/matrices/enterprise/)
- [BloodHound CE docs](https://bloodhound.specterops.io/)
- [Impacket](https://github.com/fortra/impacket)
- [TryHackMe](https://tryhackme.com/)
- [Hack The Box Academy](https://academy.hackthebox.com/)
