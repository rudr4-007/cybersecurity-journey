# Digital Forensics and Incident Response (DFIR)

## Purpose

Digital forensics applies repeatable methods to identify, preserve, acquire, examine, analyse and report digital evidence. Incident response coordinates containment, eradication, recovery and improvement. The two disciplines overlap but have different primary goals: forensic integrity/evidence and operational risk reduction.

## Evidence principles

- **Integrity:** demonstrate that evidence has not changed since acquisition; use cryptographic hashes such as SHA-256.
- **Authenticity:** show where evidence came from and how it was obtained.
- **Completeness:** record limitations, missing sources and collection gaps.
- **Repeatability:** document tool/version, commands, time, settings and procedure.
- **Chain of custody:** record every transfer, access, storage location and handler where formal evidence requirements apply.

Maintain originals read-only when practical, work from verified copies, restrict access and protect notes. A hash only proves equality to the hashed value; it does not prove source authenticity by itself.

## Incident response phases

Preparation includes roles, tooling, backups, contacts, tabletop exercises and legal/privacy requirements. Detection/analysis confirms whether an event is an incident, scopes affected systems and preserves evidence. Containment limits damage. Eradication removes root causes. Recovery restores trustworthy operations with heightened monitoring. Lessons learned update controls and procedures.

Containment decisions must balance business impact, attacker activity, safety and evidence. Disconnecting a system may stop activity but destroy volatile evidence or disrupt critical operations. Follow the incident commander and approved playbook.

## Acquisition types

- Live response: volatile memory, running processes, network connections, open files and logged-in users.
- Disk acquisition: forensic image or logical collection of files and metadata.
- Network capture: packet or flow evidence.
- Cloud/SaaS acquisition: audit logs, object versions, snapshots, identity events and provider exports.
- Mobile acquisition: platform-specific backup/log/artifact capture within lawful authority.

Acquisition method determines what can be recovered. Document whether evidence is full disk, logical, sparse, volatile or provider-exported.

## Windows artefacts

Important sources include Security/System/Application logs, Sysmon, PowerShell logs, Prefetch, Amcache, Shimcache/AppCompatCache, Registry hives, NTFS MFT, USN Journal, LNK files, Jump Lists, scheduled tasks, services, browser history/cache/download records, Recycle Bin metadata, Defender detections and Volume Shadow Copies. Artefact existence and interpretation vary by OS version/configuration; timestamps can reflect different actions and are not always execution proof.

## Linux artefacts

Common sources include systemd journal, auth logs, shell histories (incomplete and user-modifiable), SSH authorised_keys/known_hosts, cron/systemd timers, package logs, process accounting if enabled, auditd, `/var/log`, filesystem metadata, browser artefacts, service configs and command history. Root compromise can tamper with local evidence; remote logging helps.

## Network forensics

Analyse DNS, DHCP, proxy, firewall, VPN, NetFlow/IPFIX, Zeek, Suricata and PCAPs. Correlate 5-tuples, DNS names, TLS metadata, timestamps and endpoint events. NAT and proxies require translation logs to attribute activity. Encrypted traffic limits content visibility; use endpoint telemetry and metadata.

## Memory forensics

RAM may contain processes, loaded modules, network sockets, command-line data, injected memory, credentials/tokens and other volatile artefacts. Acquisition can change memory and may require specialist tools. Volatility 3 analyses memory images using OS symbols and plugins. Validate OS profile/symbols, plugin output and limitations; a plugin result is not self-authenticating proof.

## Disk forensics

Autopsy and The Sleuth Kit can inspect forensic images, filesystem structures, deleted-file remnants, timelines, hashes and metadata. Understand partition tables, filesystems, allocation, journaling, snapshots and SSD TRIM. Deleted data may be unrecoverable or overwritten. Do not interpret a file timestamp without considering copy, extraction, timezone and filesystem semantics.

## Timeline analysis

Normalise time zones, record clock drift, distinguish creation/modification/access/metadata-change times, and correlate event sources. Build a timeline from independent evidence: logon, process, network, file, registry, persistence and cloud audit events. Record confidence and alternative explanations.

## Tools

Autopsy, Volatility 3, Wireshark, Zeek, Suricata, Sysmon and Velociraptor each solve different problems. Learn acquisition formats, plugin versions, artifact sources, export behaviour, chain-of-custody and evidence validation. Use legal sample images or controlled lab data.
