# Active Directory Domain Services Architecture

## What Active Directory is

Active Directory Domain Services (AD DS) is Microsoft's directory service for centrally managing identities, computers, groups, authentication, authorization and policy in Windows domains. A domain is a logical administrative/security boundary with directory data replicated between domain controllers. A forest contains one or more domains that share schema, configuration and a global catalog; forest boundaries are highly significant for trust and security.

## Core objects

- User: identity with attributes and security principal SID.
- Computer: domain-joined machine account, commonly ending in `$` in some representations.
- Group: collection of principals for access assignment.
- Organizational Unit (OU): container used for delegation and Group Policy linking.
- Group Policy Object (GPO): policy settings applied to users/computers.
- Domain controller (DC): server hosting AD DS and authentication/directory services.
- Global Catalog: partial, searchable representation of forest objects.
- Schema: object classes and attributes.

## Naming and structure

AD uses DNS names and LDAP distinguished names. Example DN: `CN=Alice,OU=Staff,DC=corp,DC=example`. LDAP paths and DNS domain names are related but not identical. Sites and subnets represent physical/network topology and influence replication and client DC selection.

## Authentication and authorization

Authentication often uses Kerberos; NTLM may remain for compatibility. After authentication, Windows access tokens contain SIDs and privileges. Authorization evaluates security descriptors, DACLs and group memberships. A user being able to authenticate does not imply access to every resource.

## Group Policy

GPOs contain computer and user policy settings. They can configure password policy (domain-wide fine-grained policies also exist), firewall, scripts, software deployment, audit policy, Windows Update, security options and restrictions. GPOs are linked to sites, domains and OUs. Inheritance, link order, enforced/blocked inheritance, security filtering and WMI filters influence application. Use `gpresult /h report.html` and Group Policy Management to troubleshoot.

## Trusts

Trust relationships allow authentication across domains/forests. Common concepts include parent-child, tree-root, external and forest trusts, with direction (one-way/two-way), transitivity and selective authentication. A trust is not a blanket grant to all resources; resource ACLs still matter. Review trust configuration, SID filtering, selective authentication and legacy relationships.

## Replication and operations

AD replication distributes directory changes among domain controllers. Sites, site links, replication schedules, DNS and time synchronisation matter. SYSVOL contains policy/script content and replicates using supported mechanisms. Monitor replication health, backups, DC role holders, time hierarchy and DNS records.

## Administrative tools

- Active Directory Users and Computers (ADUC): common object management.
- Active Directory Administrative Center: modern management UI.
- Group Policy Management Console (GPMC): GPO management.
- `Get-ADUser`, `Get-ADGroup`, `Get-ADComputer`: RSAT PowerShell cmdlets.
- `nltest`, `dcdiag`, `repadmin`, `gpresult`, `whoami /all`: diagnostics.

These tools require appropriate modules/permissions. Use read-only inventory for auditing where possible.

## Security boundaries

Protect domain controllers as Tier 0 assets. Restrict interactive logon, admin delegation, service accounts, backup access and management network paths. Separate workstation, server and identity administration. Use dedicated privileged accounts, PAWs/secure admin workstations, MFA, LAPS, strong backup controls, monitoring and tested recovery.
