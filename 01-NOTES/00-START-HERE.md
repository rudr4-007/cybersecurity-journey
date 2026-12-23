# Start Here — Study Order, Lab Rules and Competency Checklist

## First objective

Learn what commands and tools actually do. Cybersecurity is not memorising Kali menus; it requires understanding operating systems, networks, applications, evidence and risk.

## Recommended order

### Phase 1 — First month
1. Linux terminal, filesystem, core commands, permissions and text processing.
2. Networking: OSI/TCP-IP, IP addresses, ports, TCP/UDP, DNS and HTTP.
3. Git/GitHub: repositories, commits, pushes, branches and `.gitignore`.
4. Python: functions, exceptions, files, JSON, regex and logging.
5. Practise OverTheWire Bandit and inspect your own traffic with Wireshark.

### Phase 2 — Months 2–4
1. Bash scripting and Linux services/logs.
2. Windows and PowerShell fundamentals.
3. C fundamentals and computer architecture.
4. Web architecture, HTTP, cookies, sessions and APIs.
5. PortSwigger Web Security Academy and OWASP Juice Shop.

### Phase 3 — Months 4–12
1. Networking troubleshooting and packet analysis.
2. Web application security and secure coding.
3. Penetration-testing methodology and reporting.
4. Blue-team fundamentals: logs, SIEM, detection, ATT&CK and incident response.
5. Build an isolated home lab and document projects.

### Later specialisations
Active Directory and red teaming; cloud and container security; AppSec and DevSecOps; malware analysis; reverse engineering; exploit development; mobile, IoT, wireless, OT/ICS and AI security.

## Competency checklist

You can move beyond the foundation stage when you can:
- Navigate Linux without a graphical file manager.
- Explain paths, permissions, users and processes.
- Use pipes, redirection, `grep`, `find`, `sort`, `cut`, `awk` and `sed` on sample data.
- Write a Bash script with arguments, conditions, loops, functions and error handling.
- Explain OSI/TCP-IP and trace a DNS-to-HTTPS connection.
- Calculate basic IPv4 subnets and interpret a routing table.
- Identify common TCP/UDP ports and interpret a Wireshark capture.
- Write Python scripts that parse files, handle errors and communicate with a lab service.
- Use Git to stage, commit, inspect history and push.
- Define authorised scope before any security test.

## Safe, low-cost lab

Start with Windows plus WSL2 Ubuntu or one Ubuntu VM. Add Kali later as a toolkit, not your only OS. Use browser-based labs if your PC has limited RAM. If you use VMs, take snapshots and keep vulnerable targets on host-only or isolated networks. Do not bridge vulnerable machines onto a public or college network.

## Lab notebook template

- **Objective:** what are you learning?
- **Scope:** which machine/app/training room is authorised?
- **Environment:** OS, version, tool versions.
- **Method:** what did you do and why?
- **Observation:** what output/evidence did you see?
- **Interpretation:** what does it mean?
- **Fix/lesson:** what would prevent or detect the issue?
- **Next step:** what will you practise next?

## Free references

- [Linux Journey](https://linuxjourney.com/)
- [OverTheWire Bandit](https://overthewire.org/wargames/bandit/)
- [Cisco Networking Academy](https://www.netacad.com/)
- [Wireshark User's Guide](https://www.wireshark.org/docs/wsug_html/)
- [Python Tutorial](https://docs.python.org/3/tutorial/)
- [Git Book](https://git-scm.com/book/en/v2)
- [PortSwigger Web Security Academy](https://portswigger.net/web-security)
- [MITRE ATT&CK](https://attack.mitre.org/)
