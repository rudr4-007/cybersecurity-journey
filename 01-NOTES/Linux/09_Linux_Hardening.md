# Linux Hardening and Secure Administration

## Hardening principles

Use minimal installation, timely patching, least privilege, secure boot where available, strong identity controls, protected secrets, network segmentation, audit logging and recoverable backups. Hardening is risk reduction, not a one-time checklist.

## Host inventory

```bash
uname -a
cat /etc/os-release
systemctl --type=service --state=running
ss -lntup
findmnt
lsblk -f
sudo apt list --upgradable
```

Identify installed software, exposed listeners, enabled services, privileged users, scheduled tasks, mount options, remote access paths and backup status. Compare against an approved baseline such as CIS Benchmarks where appropriate.

## Accounts and privilege

Remove/disable stale accounts, avoid shared admin accounts, restrict sudo, use MFA for remote privileged access where supported, rotate credentials after exposure, protect SSH private keys and audit group membership. Service users should not be able to log in interactively unless needed.

## Service and network hardening

Disable unused services; bind management services to required interfaces; restrict inbound traffic with host/network firewalls; use secure protocol versions; review systemd sandboxing; and avoid exposing databases or administrative interfaces publicly.

## Mandatory access control

SELinux and AppArmor enforce policies beyond Unix mode bits. SELinux uses labels and policy types; AppArmor commonly uses path-based profiles. Do not disable them simply to make an application work. Investigate denials, adjust policy narrowly and maintain enforcement.

## Filesystems and kernel protections

Review mount options such as `nodev`, `nosuid` and `noexec` where compatible with workload needs. Use secure permissions for `/tmp`, secrets and application data. Kernel hardening includes address-space randomisation, kernel pointer restrictions, module signing/policy, attack-surface reduction and timely kernel updates. Some controls are distribution- or boot-policy-dependent.

## Firewalling

Use nftables or the distribution's supported firewall abstraction. Default-deny inbound policies are common for workstations/servers, with explicit allows for required services. Document rules, test management access and log meaningful events without flooding storage. UFW and firewalld are frontends; learn their underlying policy model.

## Integrity and backups

Use signed package updates, file integrity monitoring for critical paths, secure boot where supported, immutable/offline backups and restore tests. A backup that has never been restored is not verified. Protect backup credentials separately from the systems being backed up.

## Audit and response

Collect authentication, sudo, service, kernel, package, firewall and application logs centrally. Protect logs from tampering, synchronise time and alert on unexpected privileged changes, new listeners, disabled security agents, modified startup files and unusual account creation. Preserve evidence before remediation when incident response requires it.
