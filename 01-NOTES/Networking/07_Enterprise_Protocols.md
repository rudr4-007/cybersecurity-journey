# Enterprise and Internet Protocol Reference

This note describes protocol purpose, security expectations and common operational concerns. Port numbers are conventional; confirm actual services instead of relying on a port scan label.

## Remote administration

- **SSH:** encrypted remote shell, file transfer and tunnelling. Prefer modern key algorithms, protected private keys, host-key verification, MFA or short-lived certificates where possible, least-privilege accounts and restricted network exposure. Disable obsolete algorithms and password login where a secure key/certificate workflow is practical.
- **Telnet:** unencrypted interactive terminal protocol. Avoid on untrusted networks; replace with SSH.
- **RDP:** Windows remote desktop protocol. Restrict to managed access paths, use MFA, Network Level Authentication, patching, gateway/VPN or zero-trust access, and log successful and failed logons.
- **VNC:** remote framebuffer protocol; security depends on implementation and tunnelling/authentication. Do not expose weak VNC endpoints to the Internet.

## File and print services

- **FTP:** classic control/data channels and no encryption by default. FTPS wraps FTP in TLS; SFTP is file transfer over SSH and is not FTP.
- **SMB:** file/printer sharing and Windows domain operations. Disable SMBv1, restrict 445/TCP, require signing where appropriate, use modern authentication, least privilege, patching and audit shares/ACLs. SMB encryption is available in supported deployments.
- **NFS:** network filesystem protocol; secure exports, identity mapping, host access, Kerberos options and least privilege matter.

## Email

- **SMTP:** message transfer between mail clients and servers or between servers. Submission commonly uses authenticated ports 587 or 465 depending on configuration; server-to-server SMTP commonly uses TCP/25.
- **IMAP:** synchronises mailboxes and folders; POP3 retrieves mail in a simpler model. Use TLS and strong authentication.
- Email domain protections: SPF authorises sending hosts; DKIM signs selected message content/headers; DMARC defines alignment and receiver policy/reporting. These reduce spoofing but do not prove that a message is benign or that the sender account is uncompromised.

## Directory and identity protocols

- **LDAP:** directory access protocol. Protect credentials in transit with TLS; use least-privilege bind accounts, narrow search bases, safe filters and input escaping.
- **Kerberos:** ticket-based network authentication; time synchronisation and key secrecy are critical. See the Active Directory notes.
- **RADIUS:** centralised network access authentication/authorisation/accounting, often for 802.1X and VPNs. Protect shared secrets and prefer modern EAP methods with certificate validation.
- **TACACS+:** AAA protocol commonly used for network-device administration; separate authentication, authorisation and accounting.

## Monitoring and time

- **SNMP:** network management protocol. SNMPv1/v2c community strings are weak shared secrets; prefer SNMPv3 authentication and privacy. Restrict management plane access.
- **Syslog:** message transport/format for logs. Use reliable transport and TLS where supported, authenticate senders, manage timestamps and protect central log storage.
- **NTP:** clock synchronisation. Time accuracy is essential for event correlation, certificates and Kerberos. Restrict clients/servers and monitor unusual time offsets.

## Database and application services

Databases such as PostgreSQL, MySQL/MariaDB, SQL Server and MongoDB have different wire protocols and access models. Do not expose management ports publicly by default. Require TLS, authentication, network restrictions, least-privilege service accounts, secure backups, patching and audit logging. Application code must use parameterised queries and robust authorization.

## Protocol analysis checklist

For every protocol, learn: purpose; message structure; client/server roles; state machine; transport and default port; authentication method; encryption/integrity; trust assumptions; common misconfiguration; logging evidence; and secure deployment guidance. Protocol specifications and vendor documentation are the authoritative sources.
