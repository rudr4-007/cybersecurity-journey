# Linux Networking and Remote Administration

## 1. Inspect interfaces and routes

```bash
ip addr                 # interfaces and IP addresses
ip link                 # link state and MAC addresses
ip route                # routing table
hostname -I             # local IP addresses on many distributions
ss -tuln                # listening TCP/UDP sockets
ss -tp                  # TCP sockets and process info where permitted
```

Prefer modern `ip` and `ss`; older guides may use `ifconfig` and `netstat`.

## 2. Test connectivity and name resolution

```bash
ping -c 4 1.1.1.1
dig example.com
getent hosts example.com
curl -I https://example.com
tracepath example.com      # if installed
```

A failed ping does not prove a host is down; ICMP may be filtered. DNS, routing, firewall policy and service availability are separate questions.

## 3. SSH

SSH provides encrypted remote login and related capabilities. Use keys rather than reused passwords where possible.

```bash
ssh user@lab-host
ssh -p 2222 user@lab-host
ssh-keygen -t ed25519 -C "student-lab-key"
ssh-copy-id user@lab-host      # if available and authorised
scp report.txt user@lab-host:~/reports/
sftp user@lab-host
```

Protect private keys. Never commit a private key to GitHub. Use a passphrase and correct permissions. Verify host keys; do not ignore host-key warnings without investigation.

## 4. Network utilities

- `curl`: make HTTP requests and inspect responses.
- `wget`: retrieve files; verify source and checksum before running downloads.
- `dig`: DNS query utility.
- `ss`: inspect sockets.
- `nc` / Netcat: test TCP/UDP connectivity in a lab.
- `tcpdump`: capture packets from an authorised interface.
- `traceroute` / `tracepath`: inspect network path behaviour.

Example local check: `nc -vz 127.0.0.1 8000`.

## 5. Host firewall basics

Linux may use `ufw`, `nftables` or another manager. Learn policy before editing. On a disposable Ubuntu VM, inspect with `sudo ufw status verbose`. Do not change firewall rules remotely without ensuring you will retain SSH access and have a rollback path.

## Resources

- [OpenSSH manual pages](https://www.openssh.com/manual.html)
- [curl documentation](https://curl.se/docs/)
- [iproute2 documentation](https://wiki.linuxfoundation.org/networking/iproute2)
- [nftables wiki](https://wiki.nftables.org/)
- [UFW documentation](https://help.ubuntu.com/community/UFW)
