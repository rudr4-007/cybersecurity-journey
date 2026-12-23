# Kali Linux, Parrot Security and Security Tool Reference

## What Kali and Parrot are

Kali Linux and Parrot Security are Linux distributions curated for security work. They include or package testing, forensics, reverse-engineering, privacy and development tools. They do not automatically make testing lawful or safe, and their tools do not replace knowledge of protocols, operating systems or software.

Use a general-purpose Linux system for daily computing and administration. Run Kali/Parrot in a virtual machine or dedicated lab image where possible. Verify downloaded images using the official checksum/signature instructions. Keep snapshots and separate vulnerable targets from public or college networks.

## Package and system basics

```bash
cat /etc/os-release
uname -a
sudo apt update
apt search wireshark
apt show nmap
sudo apt install nmap wireshark-common
man nmap
```

Tool package names and options change; use official tool documentation and `--help`. Do not install random scripts or repositories as root without verifying provenance.

## Important tools and what they do

- **Nmap:** host discovery, port scanning, service/version detection and scriptable enumeration. It sends probes and can trigger alarms; scan only approved ranges.
- **Wireshark/TShark:** GUI and command-line packet analysis.
- **tcpdump:** command-line packet capture and filtering.
- **Ncat/Netcat:** connection testing, simple listeners and data transfer in a controlled lab.
- **Burp Suite Community:** intercepting proxy and manual web request inspection; professional automated features differ by edition.
- **OWASP ZAP:** free web proxy/scanning platform for authorised testing.
- **Metasploit Framework:** modular framework for vulnerability validation and controlled testing in labs.
- **Impacket:** Python protocol implementations and examples useful for Windows network protocol study; use only in owned/authorised environments.
- **BloodHound CE:** graph analysis for Active Directory identity relationships and permissions.
- **Amass/Subfinder/httpx:** asset inventory and web service discovery; only within authorised scope.
- **theHarvester/Shodan/Recon-ng:** OSINT and exposure research; respect privacy, platform terms and scope.
- **Ghidra:** reverse engineering and binary analysis.
- **Autopsy/Volatility:** disk and memory forensic analysis.
- **Wazuh/Splunk/Sentinel/Elastic:** log collection, search, alerting and security operations.

## Safe first commands

```bash
# Identify the local machine and network
ip addr
ip route
ss -lntup

# Scan only the local loopback host
nmap -sV 127.0.0.1

# Inspect local web headers from a service you control
curl -I http://127.0.0.1:8000

# Start a temporary HTTP server bound to loopback only
python3 -m http.server 8000 --bind 127.0.0.1

# Hash a lab file
sha256sum sample.txt
```

## Tool use discipline

Before running any tool, define target ownership, exact IP/domain/path, allowed test types, rate limits, time window, data-handling requirements and stop conditions. Save tool version and command line. Understand false positives and service impact. Keep raw evidence separate from interpreted findings. Do not run exploitation, credential testing, persistence, evasion, wireless disruption or broad scanning on systems without explicit written permission.
