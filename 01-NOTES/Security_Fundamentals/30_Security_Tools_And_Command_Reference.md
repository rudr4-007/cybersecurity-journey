# Cybersecurity Tools and Command-Line Reference

This is a tool-selection and interpretation guide, not an invitation to run tools against arbitrary hosts. Every active test requires an owned target or explicit written authorisation, exact scope, permitted methods, rate limits and a stop condition.

## General Linux diagnostics

```bash
ip -br addr                 # interface/address summary
ip route                    # routing table
ss -lntup                   # listening TCP/UDP sockets and processes (permissions vary)
ps aux                      # process inventory
systemctl status ssh        # service status
journalctl -u ssh            # service logs
dig example.com             # DNS query
curl -I https://example.com # HTTP headers
openssl s_client -connect example.com:443 -servername example.com
sha256sum file.bin
file file.bin
strings -a file.bin | head
```

These examples inspect the local system or public protocol metadata; use approved scope for active requests. `openssl s_client` connects to the specified host and should not be used for broad probing.

## Nmap

Nmap supports host discovery, TCP/UDP scanning, service detection, OS fingerprinting and NSE scripts. Understand scan type, privilege requirements, timing, retransmissions, filtering and the difference between a port state and a confirmed vulnerability.

Safe local command:

```bash
nmap -sV 127.0.0.1
```

For an approved lab target, replace the target with the exact address in the engagement scope and use only the options approved by the owner. Common option concepts include `-sT` TCP connect scan, `-sU` UDP scan, `-sV` service/version detection, `-O` OS fingerprinting, `-p` port selection, `-oN` normal output and `-oA` multiple formats. Some NSE scripts are intrusive or potentially disruptive; read each script's documentation before use. Do not apply `-A`, broad port ranges or high timing on production systems without explicit approval.

Interpretation:
- open: an application accepted the probe.
- closed: host responded but no listener appears to be present.
- filtered: probe could not determine state due to filtering/no response.
- open|filtered: response cannot distinguish the two possibilities.

Nmap output is time- and vantage-point-specific. Service version guesses can be wrong; validate with system inventory and safe follow-up.

## DNS and OSINT utilities

- `dig`, `host`, `nslookup`: query DNS records.
- `whois`/RDAP clients: registration metadata; privacy redaction and registry rules vary.
- `amass`: asset discovery and DNS intelligence.
- `subfinder`: passive subdomain discovery from supported sources.
- `httpx`: HTTP service probing/metadata collection.
- `theHarvester`: collection from supported public sources.
- `Shodan`: Internet-exposure search engine; results can be stale.
- `Recon-ng`: modular OSINT framework; verify current module compatibility.

Use only domains/organisations approved for the work; external data sources have separate terms and privacy implications. Treat results as candidates requiring ownership and scope validation.

## Web proxies and scanners

Burp Suite Community and OWASP ZAP intercept browser requests, inspect/modify traffic, map application paths and help test web behaviour. Set browser proxy/certificate trust only in a dedicated test profile. Do not install interception CAs in a personal/production browser. Keep proxy history private because it may contain cookies, tokens and personal data. Automated active scans can change state or overload services; use lab targets and safe scan settings.

## Metasploit Framework

Metasploit is a modular framework with auxiliary, exploit, payload, post and encoder-related components. Learn workspace/project organisation, module metadata, target compatibility, required options, check support, logging and cleanup. Use intentionally vulnerable VMs and a private lab network only. A module's `check` result may be unsupported/inconclusive; a successful execution does not establish permission or business impact beyond the lab.

Safe learning workflow without an exploitation recipe: read official framework documentation; identify module type; inspect module metadata and required options; understand expected service/version; check target snapshot and isolation; obtain approval; run only an approved lab exercise; collect minimal evidence; restore snapshot; and document remediation. Avoid persistence, stealth, credential theft and destructive actions.

## Impacket and Windows protocol tooling

Impacket implements SMB, MS-RPC, Kerberos and other protocol functionality in Python. It is useful for protocol study and approved Windows lab administration/testing. Its examples may be powerful and are not safe to run indiscriminately. Read protocol docs, version-specific help and code before use. Protect any directory data and credentials; do not export secrets from third-party environments.

## Active Directory graph and administration tools

- BloodHound CE: graph relationships and permissions; collection data is highly sensitive.
- PowerView: PowerShell AD enumeration functions; review commands and data scope.
- Rubeus: Kerberos interaction/testing utility; use only in isolated AD labs and understand credential/ticket sensitivity.
- NetExec: maintained network protocol/Windows assessment framework; verify current project and usage terms.
- RSAT/AD PowerShell: supported administrative inventory/configuration.

Defensive use includes finding excessive rights, stale accounts, delegation, group nesting, service-account exposure and misconfigured GPOs. Secure collected datasets and do not run privileged operations without approval.

## Packet tools

Wireshark/TShark decode PCAP; tcpdump captures at an interface; Zeek produces structured connection/protocol logs; Suricata performs signature/anomaly-oriented IDS/IPS functions. Capture only permitted traffic. Use correct capture versus display filter syntax. Preserve original evidence and report capture drop counts and vantage point.

## Defensive platforms

- Wazuh: agent/manager/indexer/dashboard, rules, decoders, vulnerability detection and file integrity monitoring.
- Splunk: SPL searches, dashboards and correlation.
- Microsoft Sentinel: KQL, analytics rules, workbooks and incident handling.
- Elastic Security: ECS, KQL/ES|QL concepts and detections.
- Sysmon: endpoint event telemetry.
- Sigma: portable log detection format.
- YARA: file/memory pattern rules.
- Velociraptor: endpoint collection and DFIR.

## Reverse engineering and forensics

Ghidra analyses binaries; GDB/LLDB debug programs; Autopsy/The Sleuth Kit inspect disk images; Volatility 3 analyses memory images; Binwalk helps inspect firmware. Validate tool output, symbols, formats and source evidence. Never execute unknown malware on your regular workstation.

## Secrets and source hygiene

Use Gitleaks or platform secret scanning to detect accidental secrets in repositories. If a real secret is exposed, revoke/rotate first, then clean history where appropriate. A scanner can miss obfuscated or encoded secrets; manual review and secret-management practices remain necessary.
