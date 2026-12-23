# CTF Practice, Learning Platforms, Portfolio and Professional Reporting

## 1. How to approach a challenge

1. Read rules and scope.
2. Identify category: Linux, web, network, forensics, crypto, reverse engineering or pwn.
3. List what you know and what evidence is missing.
4. Form a hypothesis and test one thing at a time.
5. Record commands, outputs and reasoning in private notes.
6. After solving, explain the concept rather than copying a walkthrough.
7. Publish a write-up only if platform rules allow it; otherwise keep it private until permitted.

## 2. Practice platforms

| Platform | Focus | Access note |
|---|---|---|
| [OverTheWire Bandit](https://overthewire.org/wargames/bandit/) | Linux shell | Free |
| [TryHackMe](https://tryhackme.com/) | Guided security rooms | Free rooms plus paid content |
| [Hack The Box Academy](https://academy.hackthebox.com/) | Structured skills modules | Free modules plus paid content/credits |
| [PortSwigger Academy](https://portswigger.net/web-security) | Web vulnerabilities | Free labs |
| [picoCTF](https://picoctf.org/) | Beginner CTF categories | Free platform; current events vary |
| [Root-Me](https://www.root-me.org/) | Broad technical challenges | Free community challenges |
| [CryptoHack](https://cryptohack.org/) | Cryptography | Free challenges |
| [CyberDefenders](https://cyberdefenders.org/) | Blue-team/DFIR | Free and paid content varies |
| [Blue Team Labs Online](https://blueteamlabs.online/) | Investigations | Free and paid content varies |
| [pwn.college](https://pwn.college/) | Systems/exploitation | Free learning platform |
| [VulnHub](https://www.vulnhub.com/) | Vulnerable VMs | Free community images; isolate VMs |
| [CTFtime](https://ctftime.org/) | Find competitions | Event terms vary |

## 3. GitHub portfolio standards

A good repository has a clear README, problem statement, setup steps, architecture, tested versions, safe sample data, tests, usage examples, limitations and license where appropriate. Use `.gitignore`; never commit credentials, private keys, raw packet captures or sensitive data.

Useful Git commands:

```bash
git status
git diff
git add <file>
git commit -m "Add DNS fundamentals notes"
git log --oneline --decorate -10
git push
git pull --rebase
```

A commit is local history; `git push` sends commits to the remote repository. A public GitHub repository is not a secure vault.

## 4. Professional report structure

Title/date/author/version; executive summary; scope and exclusions; methodology and limitations; findings with severity and business impact; redacted evidence; reproduction conditions; root cause; remediation/references; retest status.

## 5. Career portfolio milestones

- Year 1: Linux/networking notes, Python utilities, small home lab.
- Year 2: web/API assessment, AD lab documentation and CTF write-ups.
- Year 3: SOC/detection project and cloud/DevSecOps project.
- Year 4: polished capstone showing offensive validation, defensive detection and remediation.

## Resources

- [Git Book](https://git-scm.com/book/en/v2)
- [GitHub Skills](https://skills.github.com/)
- [GitHub repository documentation](https://docs.github.com/en/repositories)
- [HackerOne documentation](https://docs.hackerone.com/)
- [OWASP Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
