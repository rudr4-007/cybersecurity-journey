# Linux Security Hardening and Host Monitoring

## 1. Baseline hardening

Hardening reduces unnecessary attack surface and makes a system safer:

- Install security updates from trusted repositories.
- Remove/disable services you do not need.
- Use standard accounts and elevate with `sudo` only when necessary.
- Protect SSH; prefer keys, test key access before disabling password login, and restrict who can connect.
- Apply least-privilege file/directory permissions.
- Configure host firewall rules deliberately.
- Use secure backups and test restoration.
- Protect secrets and private keys.
- Enable time synchronisation for reliable log correlation.
- Monitor authentication and service logs.

## 2. System inventory

```bash
cat /etc/os-release
uname -a
systemctl --type=service --state=running
ss -tuln
sudo ufw status verbose       # where UFW is used
```

Inventory helps you understand expected services before making changes.

## 3. Logs and security signals

Potential signals include repeated failed authentication, unexpected users, changed SSH configuration, unusual listening ports, unexpected scheduled tasks, service failures and package installation events. One signal is not proof of compromise; correlate evidence and check benign explanations.

## 4. File integrity

```bash
sha256sum important-file
```

A hash helps detect change only when the expected digest is trusted and protected. A hash alone does not prove a file is safe.

## 5. Backups and recovery

Use the 3-2-1 principle where practical: three copies, two different media/types, one off-site or otherwise isolated. Encrypt sensitive backups and test restoration; an untested backup is only an assumption.

## Resources

- [CIS Controls](https://www.cisecurity.org/controls)
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks)
- [Ubuntu Security](https://ubuntu.com/security)
- [OpenSSH security guidance](https://www.openssh.com/security.html)
- [Lynis open-source auditing tool](https://cisofy.com/lynis/)

Use guides that match your exact distribution/release. Do not apply server hardening changes to a machine you rely on without a rollback plan.
