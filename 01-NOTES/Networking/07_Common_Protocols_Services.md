# Common Network Protocols and Services

## 1. Remote administration and file transfer

- SSH (22): encrypted remote login, tunnelling and file transfer.
- SFTP: file-transfer subsystem over SSH.
- FTP (20/21): legacy file transfer; plain FTP does not protect credentials/data.
- RDP (3389): Windows remote desktop; protect with MFA, network restrictions and secure gateways.
- SMB (445): Windows file/printer sharing; restrict exposure and patch systems.

## 2. Email

- SMTP: mail submission/transfer.
- IMAP: server-side mailbox access/synchronisation.
- POP3: mail retrieval.
- SPF, DKIM and DMARC help authenticate/handle email domains and reduce spoofing; they do not make every email trustworthy.

## 3. Directory and network management

- LDAP: directory access protocol.
- Kerberos: ticket-based network authentication, widely used in Active Directory.
- SNMP: network device monitoring/management; secure versions and strong configuration matter.
- NTP: time synchronisation; accurate time is important for correlating logs.

## 4. Database services

Common examples include MySQL/MariaDB (3306), PostgreSQL (5432), Microsoft SQL Server (1433) and Redis (6379). Databases should not be exposed publicly by default. Use network restrictions, authentication, TLS where appropriate, least privilege and patching.

## 5. Learn protocol behaviour

Do not memorise ports alone. For each service, understand its purpose, transport, authentication method, encryption, logs, firewall paths and common misconfigurations.

## Resources

- [IANA Port Registry](https://www.iana.org/assignments/service-names-port-numbers/service-names-port-numbers.xhtml)
- [OpenSSH](https://www.openssh.com/)
- [Microsoft SMB documentation](https://learn.microsoft.com/en-us/windows-server/storage/file-server/smb-overview)
- [Microsoft Kerberos overview](https://learn.microsoft.com/en-us/windows-server/security/kerberos/kerberos-authentication-overview)
- [RFC Editor](https://www.rfc-editor.org/)
