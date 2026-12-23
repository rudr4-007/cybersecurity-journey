# Project: Active Directory Lab and Identity Hardening

## Purpose

Understand domain identities, GPO, authentication, delegation, permissions and detection in a disposable domain. Build only on isolated infrastructure and use synthetic users/passwords. Windows Server evaluation media and licensing conditions must be checked with Microsoft; do not redistribute images or activation workarounds.

## Architecture

A small lab can contain one domain controller, one Windows client, one member server and an optional monitoring VM. Use an internal/host-only virtual switch and a lab DNS domain that cannot be confused with a real organisation. Do not use real credentials or connect the domain to college/home networks.

## Build concepts

- Configure static lab addressing and DNS.
- Install AD DS role and create a forest/domain using official Microsoft procedures.
- Create OUs for users, workstations, servers and service accounts.
- Create synthetic users and role groups.
- Join client/server VMs to the domain.
- Build GPOs for password/lockout, firewall, audit policy, Windows Update and workstation restrictions.
- Configure a dedicated administrative account and avoid everyday use of domain admin.
- Enable suitable event logging and forward telemetry.

## Identity inventory

Collect users, groups, computers, SPNs, trusts, OU/GPO links, privileged memberships, service accounts and ACLs. Use RSAT/PowerShell read-only commands first. Protect exports because domain inventories reveal enterprise structure.

## Security review

Review privileged group membership, delegated permissions, service account lifecycle, local admin control, delegation, LDAP/SMB signing, NTLM usage, GPO ACLs, certificate services, backup rights and DC exposure. Use BloodHound CE only with permission and protect its collected dataset.

## Defensive tests

Generate safe administrative events such as account creation, group membership changes, GPO updates and service configuration in the lab. Verify Security/Sysmon events arrive in the monitoring platform. Document event IDs/providers, expected fields and missing telemetry. Use Atomic Red Team only with individually understood, approved tests.

## Deliverables

Domain diagram, user/group/OU model, GPO inventory, baseline configuration, risk register, event mapping, hardening changes and evidence that controls work. Keep the directory database, password files and exported graph data private.
