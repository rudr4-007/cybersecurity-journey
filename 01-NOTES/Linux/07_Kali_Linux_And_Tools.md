# Kali Linux and Security Tool Familiarisation

## 1. What Kali is — and is not

Kali Linux is a Debian-based distribution curated for penetration testing, security auditing, forensics and related tasks. It bundles many tools. Installing Kali does not make someone a penetration tester; the underlying networking, OS, web and security concepts matter more than the tool menu.

Use Kali in a VM or supported WSL environment for learning. Update it through official repositories. Do not use it against systems without explicit authorisation.

## 2. Basic Kali administration commands

```bash
cat /etc/os-release       # identify distribution/version
uname -r                  # kernel version
sudo apt update           # refresh package metadata
sudo apt full-upgrade     # review carefully before accepting updates
apt search <package>     # search packages
apt show <package>       # inspect package metadata
which nmap                # locate a command
nmap --version            # inspect tool version
```

Avoid blindly applying commands from old tutorials. Tool names, packages and defaults can change. Prefer [Kali's official documentation](https://www.kali.org/docs/).

## 3. Main tool categories

| Category | Example tools | What to learn |
|---|---|---|
| Network discovery | Nmap | Hosts, ports, service detection, scan interpretation |
| Packet analysis | Wireshark, tcpdump | Protocols, filters, evidence |
| Web testing | Burp Suite Community, OWASP ZAP | HTTP interception, request/response analysis |
| Web content discovery | ffuf | Wordlists, response analysis, rate limits |
| Frameworks | Metasploit | Modules, payload concepts, lab workflow and reporting |
| SMB/Windows protocols | Impacket | Protocol understanding and authorised Windows lab analysis |
| AD graph analysis | BloodHound CE | Relationships, permissions and attack paths in a lab |
| Password auditing | John the Ripper, Hashcat | Offline auditing with lab-generated hashes and consent |
| Wireless analysis | Wireshark, Aircrack-ng suite | 802.11 concepts and lab-only assessment |

## 4. Safe first commands

Use loopback or a private lab target you own. Do not substitute a public or college IP address.

```bash
ip addr
ip route
ss -tuln
nmap -sV 127.0.0.1
nmap --help
nmap --version
```

Do not use options intended to evade detection, overwhelm services or bypass controls. Learn scope, rate limits and impact before using discovery tools in an authorised assessment.

## 5. Burp Suite

Burp is an HTTP proxy/testing environment. Learn browser proxy settings, request/response structure, headers, cookies, parameters and response comparison. Use PortSwigger Academy or your own local vulnerable application. Do not intercept other people's traffic.

## 6. Metasploit

Metasploit is a modular penetration-testing framework. Understand exploit module, auxiliary module, payload, session and post-exploitation concepts. Practise only against intentionally vulnerable lab machines. A test should end with evidence, impact documentation and remediation—not unauthorised access or data extraction.

## 7. Tool learning rule

For every tool, answer: (1) what problem does it solve? (2) what protocol/OS feature does it use? (3) what permissions does it need? (4) how do I validate its output? (5) what is the safe scope and potential impact?

## Resources

- [Kali Linux Documentation](https://www.kali.org/docs/)
- [Kali Tools listing](https://www.kali.org/tools/)
- [Nmap Reference Guide](https://nmap.org/book/man.html)
- [Wireshark User's Guide](https://www.wireshark.org/docs/wsug_html/)
- [PortSwigger Web Security Academy](https://portswigger.net/web-security)
- [OWASP ZAP Documentation](https://www.zaproxy.org/docs/)
- [Metasploit documentation](https://docs.metasploit.com/)
- [Impacket project](https://github.com/fortra/impacket)
- [BloodHound CE](https://bloodhound.specterops.io/)

## 8. Useful command-line reference for a security lab

These commands are primarily for identifying your own machine, inspecting local configuration and working with files. Read each command's manual before using unfamiliar options.

### System and package information

```bash
cat /etc/os-release       # distribution information
uname -a                  # kernel and architecture details
id                        # current user and groups
whoami                    # current username
which nmap                # executable path (if installed)
type -a python3           # command resolution
man nmap                  # manual page
sudo apt update           # refresh package metadata
apt search wireshark      # search package catalogue
apt show wireshark        # package details
```

`apt update` refreshes package metadata; it does not itself upgrade installed packages. Review package changes before installing/upgrading software.

### Local network inspection

```bash
ip addr                   # network interfaces and addresses
ip route                  # routing table
ip neigh                  # neighbour/ARP cache
ss -tuln                  # listening TCP/UDP sockets
ping -c 4 127.0.0.1       # test local IP stack
getent hosts example.com  # use system name resolution
```

### DNS and HTTP inspection

```bash
dig example.com A
dig example.com AAAA
dig example.com MX
curl -I https://example.com
curl -v https://example.com
```

Use public demonstration domains for basic protocol learning. Do not run load tests or intrusive requests against services you do not own or have permission to test.

### File and evidence inspection

```bash
file sample.bin
sha256sum sample.bin
strings -n 8 sample.bin | head
xxd -l 64 sample.bin
hexdump -C sample.bin | head
```

These inspect file metadata, calculate a cryptographic checksum, show printable strings or display bytes. They do not establish that a file is safe. Do not execute unknown files.

### Local-only service for testing

Python can start a basic HTTP server bound to loopback for a directory you control:

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

Open `http://127.0.0.1:8000/` on the same machine to observe HTTP. Stop with Ctrl+C. Do not expose a simple development server to untrusted networks.

### Common file and text utilities

| Command | Purpose |
|---|---|
| `sha256sum` | Compute SHA-256 file checksums |
| `base64` | Encode/decode Base64 data; encoding is not encryption |
| `strings` | Extract printable text from binary data |
| `xxd` / `hexdump` | Display bytes in hexadecimal |
| `file` | Identify likely file formats |
| `diff -u` | Compare text files |
| `tar` | Create/list/extract archive files; inspect paths before extracting |
| `gzip` / `xz` | Compress/decompress files |
| `curl` | Make HTTP and other protocol requests |
| `dig` | Query DNS records |
| `ss` | Inspect sockets |

## 9. Installation and tool hygiene

- Install from official project repositories or the distribution's package manager.
- Confirm project names carefully; similarly named packages may be unrelated.
- Prefer signed packages and verify checksums/signatures when the publisher provides them.
- Keep lab snapshots before major changes.
- Record versions in your lab notes (`tool --version` where supported).
- Do not run random one-line shell installers copied from social media.
- Do not use `sudo` as a default. Understand why elevated privileges are needed.

## 10. Safe learning exercises

1. Identify your Kali/Ubuntu version and kernel.
2. Inspect your own interfaces, route table and listening sockets.
3. Query DNS for a domain and explain the answer fields.
4. Inspect HTTP response headers from a demonstration site.
5. Calculate the SHA-256 hash of a text file and compare it after editing.
6. Run the loopback-only Python HTTP server and inspect it with your browser and Wireshark.
7. Run Nmap only against `127.0.0.1` or a lab target explicitly assigned to you; explain the difference between open, closed and filtered.
