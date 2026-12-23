# Network and Infrastructure Security Assessment

## Scope

Infrastructure assessment examines network devices, servers, endpoints, remote access, identity services, segmentation and operational controls. Scope should identify network ranges, device owners, excluded third parties, test windows, permitted scan intensity and fragile/critical systems.

## Enumeration concepts

Inventory hosts, address ownership, open ports, services, versions, TLS, banners, DNS, routing, firewall rules and identity integrations. Use passive inventory and approved authenticated scanning where possible. An unauthenticated scan sees only an external view; authenticated configuration assessment can identify more issues but requires secure credential handling.

## Common service concerns

- SMB: restrict 445, disable SMBv1, require signing/encryption where appropriate, review shares/ACLs and monitor authentication.
- SSH: modern algorithms, host-key verification, least privilege, MFA/certificates, access restrictions and logging.
- RDP: restrict network path, MFA/NLA, patching, gateway, session policy and event monitoring.
- FTP/Telnet: replace plaintext protocols with SFTP/SSH or secure alternatives.
- DNS: restrict zone transfer, protect authoritative/resolver roles, validate DNSSEC and monitor unusual query patterns.
- SNMP: prefer SNMPv3; restrict managers and protect credentials.
- Databases: private network placement, TLS, least privilege and secure backups.
- VPN: MFA, device posture, route policy, patching and logging.

## Vulnerability scanning

Scanners compare services, packages and configuration with known advisories/signatures. Results depend on credential level, version detection and plugin coverage. False positives arise from banners, backports, vendor patching or inaccessible components. False negatives arise from scope gaps, unsupported plugins, segmentation or configuration. Validate exact package build and vendor advisory status.

## Configuration review

Compare routers, switches, firewalls, Linux/Windows servers and cloud networking with secure baselines. Review default accounts, management interfaces, SNMP, SSH/TLS, NTP, logging, backups, VLANs, routing, ACLs, firmware and privileged access. Do not import a benchmark blindly; assess operational requirements and exceptions.

## Internal network trust

Assume internal networks can be compromised. Segment user, server, management, identity, backup, guest and IoT zones. Require identity-aware access and monitor lateral service paths. Restrict administrative protocols and prevent endpoints from reaching management planes unnecessarily.

## Remediation validation

Prioritise externally exposed and critical assets, actively exploited vulnerabilities, unsupported software and weak identity boundaries. Apply fixes in controlled change windows, verify versions/configuration, retest service availability and capture evidence. Close findings based on verified state rather than scanner disappearance alone.
