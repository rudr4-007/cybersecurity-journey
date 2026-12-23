# Kerberos, LDAP, NTLM and Windows Identity Protocols

## Kerberos overview

Kerberos is a ticket-based authentication protocol using a trusted Key Distribution Center (KDC). In AD, the KDC service runs on domain controllers. A client authenticates and obtains a Ticket-Granting Ticket (TGT), then requests a service ticket for a target service. The service validates the ticket using its long-term key. The client generally does not send its password to every service.

Simplified flow:
1. AS exchange: client obtains a TGT after initial authentication.
2. TGS exchange: client presents TGT to request a ticket for a service principal name (SPN).
3. AP exchange: client presents service ticket to the service; mutual authentication may be used.

Time synchronisation, key secrecy, SPN correctness, encryption types and KDC availability matter. Kerberos uses tickets and authenticators with timestamps; clocks outside allowed skew can cause failures.

## Tickets and service identities

A TGT grants ability to request service tickets; it is not a universal access pass. A service ticket is encrypted for the service account key. Service principal names map services to accounts. Duplicate/misconfigured SPNs can cause authentication issues. Service accounts should have managed credentials, least privilege and limited interactive use. Group Managed Service Accounts (gMSA) can automate password management for supported services.

## Kerberos security failure classes (conceptual)

Weak service-account passwords, excessive delegation, exposed ticket material, legacy encryption, unconstrained delegation and weak administrative separation can increase risk. Defences include long random managed passwords, supported AES encryption, constrained/resource-based delegation where needed, privileged account protection, reducing service-account privilege, monitoring ticket anomalies and rotating exposed keys.

## NTLM

NTLM is a challenge-response authentication protocol retained for compatibility. It is weaker and more relay-prone than modern Kerberos in many deployment contexts. NTLMv1 should be disabled; restrict NTLM where feasible, require signing/channel binding where supported, use SMB signing, harden LDAP and prefer Kerberos. NTLM relay risk depends on protocol signing, EPA/channel binding and service configuration.

## LDAP

LDAP is a protocol to query/modify directory entries. Entries use distinguished names and attributes; filters select objects. LDAP filters have grammar and escaping rules. User input inserted into filters without escaping can cause LDAP injection or logic changes. Use safe APIs, escape filter values, constrain search base and use least-privileged bind identities.

LDAP should be protected with StartTLS or LDAPS according to design. Avoid anonymous or weak binds where not necessary. Signing and channel binding hardening can protect supported deployments. LDAP and LDAPS are not separate directory data models; they are transport/security configuration variants.

## SIDs, tokens and access checks

A Windows Security Identifier (SID) identifies a security principal. Group SIDs may appear in access tokens. Access checks compare token SIDs/privileges with object security descriptors. Deny ACEs, inheritance and group nesting can make effective access non-obvious. `whoami /all` displays useful current-token information.

## MFA and modern identity

Modern Microsoft identity uses Entra ID (formerly Azure AD), OAuth 2.0/OpenID Connect and token-based access for cloud resources. AD DS Kerberos/NTLM and Entra cloud identity are related in hybrid environments but are not the same service. Conditional Access, phishing-resistant MFA, device compliance, token protection and secure app registrations are key controls.

## Audit commands

```powershell
Get-ADUser -Filter * -Properties Enabled,LastLogonDate,PasswordLastSet
Get-ADGroupMember 'Domain Admins' -Recursive
Get-ADComputer -Filter * -Properties OperatingSystem,LastLogonDate
whoami /all
klist
nltest /dsgetdc:corp.example
```

Use these in an authorised domain, with read-only privileges when possible. Avoid collecting password material or exporting sensitive directory data beyond approved scope.
