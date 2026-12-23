# Cybersecurity Tools Reference — What to Learn and Why

This is a map, not a requirement to install every tool immediately. Learn the protocol/security concept first, then use the tool to observe it.

| Tool | Category | What to learn | Official/free resource |
|---|---|---|---|
| Nmap | Network discovery | Hosts, ports, service detection, output, scope | [Nmap Guide](https://nmap.org/book/) |
| Wireshark | Packet analysis | Layers, filters, streams, captures | [Wireshark docs](https://www.wireshark.org/docs/) |
| tcpdump | CLI packet capture | Interfaces, BPF filters, PCAP | [tcpdump](https://www.tcpdump.org/) |
| Netcat/Ncat | Network utility | TCP/UDP connectivity, local test services | [Ncat guide](https://nmap.org/ncat/guide/) |
| Burp Suite Community | Web testing proxy | HTTP requests, Repeater, browser proxy | [PortSwigger Academy](https://portswigger.net/web-security) |
| OWASP ZAP | Web testing proxy/scanner | Web testing and reporting | [ZAP docs](https://www.zaproxy.org/docs/) |
| Metasploit | Pentest framework | Modules, payload concepts, lab reporting | [Metasploit docs](https://docs.metasploit.com/) |
| ffuf | Web content discovery | Wordlists, response analysis, rate limits | [ffuf project](https://github.com/ffuf/ffuf) |
| Amass | Attack-surface mapping | DNS, asset inventory, scope | [OWASP Amass](https://github.com/owasp-amass/amass) |
| Subfinder | Subdomain discovery | Source aggregation, scope control | [ProjectDiscovery docs](https://docs.projectdiscovery.io/) |
| Shodan | Internet asset search | Public exposure context, verification | [Shodan](https://www.shodan.io/) |
| BloodHound CE | AD analysis | Graph relationships, permissions, attack paths | [Docs](https://bloodhound.specterops.io/) |
| Impacket | Windows/network protocols | SMB, Kerberos, LDAP protocol awareness | [Project](https://github.com/fortra/impacket) |
| NetExec | Network assessment | Service inventory in an authorised lab | [Project](https://github.com/Pennyw0rth/NetExec) |
| Rubeus | Kerberos research | Ticket concepts in an isolated AD lab | [Project](https://github.com/GhostPack/Rubeus) |
| PowerView | AD auditing | Directory permissions/configuration | [PowerSploit](https://github.com/PowerShellMafia/PowerSploit) |
| Splunk | SIEM | Search, dashboards, alerts | [Free training](https://www.splunk.com/en_us/training/free-courses/overview.html) |
| Wazuh | SIEM/XDR | Endpoint monitoring, rules, alerts | [Docs](https://documentation.wazuh.com/) |
| Sentinel | Cloud SIEM | KQL, analytics, incidents | [Microsoft Learn](https://learn.microsoft.com/en-us/azure/sentinel/) |
| Elastic Security | SIEM/XDR | Data ingestion, detection, investigation | [Docs](https://www.elastic.co/guide/en/security/current/index.html) |
| Sysmon | Windows telemetry | Process, network and file events | [Microsoft Sysinternals](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) |
| Sigma | Detection rules | Portable log detection logic | [SigmaHQ](https://sigmahq.io/) |
| YARA | Pattern detection | Rules for files/memory | [YARA docs](https://yara.readthedocs.io/) |
| Suricata | IDS/IPS | Network signatures and events | [Docs](https://docs.suricata.io/) |
| Zeek | Network monitoring | Protocol metadata and logs | [Docs](https://docs.zeek.org/) |
| Autopsy | Digital forensics | Disk image analysis/timelines | [Autopsy](https://www.autopsy.com/) |
| Volatility 3 | Memory forensics | Memory images and plugins | [Project](https://github.com/volatilityfoundation/volatility3) |
| Velociraptor | DFIR/endpoint | Collection, hunts, artefacts | [Docs](https://docs.velociraptor.app/) |
| Ghidra | Reverse engineering | Disassembly/decompilation/data types | [Ghidra](https://ghidra-sre.org/) |
| Docker | Containers | Images, containers, volumes, networks | [Docs](https://docs.docker.com/) |
| Kubernetes | Container orchestration | RBAC, namespaces, network policies | [Docs](https://kubernetes.io/docs/) |
| Trivy | Vulnerability scanning | Image, filesystem, IaC and SBOM scan | [Docs](https://trivy.dev/) |
| Semgrep | SAST | Code patterns, rules and triage | [Docs](https://semgrep.dev/docs/) |
| Checkov | IaC security | Terraform/cloud config checks | [Docs](https://www.checkov.io/) |
| Gitleaks | Secret scanning | Detect secrets in repositories | [Project](https://github.com/gitleaks/gitleaks) |

## Tool discipline

1. Install from official sources; verify integrity when signatures/checksums are offered.
2. Read documentation and understand permissions.
3. Use synthetic data or an authorised lab target.
4. Record tool version and exact scope.
5. Validate findings; tools have false positives and false negatives.
6. Do not publish sensitive output.
