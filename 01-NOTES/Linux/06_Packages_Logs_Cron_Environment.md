# Linux Packages, Logs, Cron, Environment and Scheduled Tasks

## Package management

Package managers resolve dependencies, verify package metadata and install, upgrade or remove files. Debian/Ubuntu commonly use APT and dpkg; Fedora/RHEL use DNF/RPM; Arch uses pacman. Repositories and signing keys are trust anchors.

```bash
sudo apt update
apt list --upgradable
sudo apt upgrade
apt show nmap
dpkg -L openssh-client
dpkg -S /usr/bin/ssh
```

`apt update` refreshes metadata; it does not itself upgrade packages. Prefer signed official repositories, verify third-party repository owners and remove obsolete sources. Avoid piping arbitrary Internet scripts directly into a root shell. Pinning and reproducible builds require careful maintenance.

## Logs

Logs describe authentication, services, kernel, applications, package operations, audit events and network/security telemetry. Common locations include `/var/log/auth.log`, `/var/log/secure`, `/var/log/syslog`, `/var/log/messages`, `journalctl` and application-specific directories. Names vary across distributions.

```bash
journalctl -b
journalctl -u ssh --since today
grep -i 'failed' /var/log/auth.log
last
lastb
```

Logs can be rotated, dropped, tampered with or time-shifted. Centralise security-relevant logs, restrict write access, preserve timestamps and monitor ingestion health. Do not assume a missing event proves that an action did not occur.

## logrotate

`logrotate` manages size/time-based rotation, compression, retention and post-rotation actions. Ensure applications reopen rotated files and retention meets legal/operational needs. Disk exhaustion from logs can cause outages; alert on volume and ingestion pipeline health.

## cron and timers

Cron schedules commands using minute, hour, day-of-month, month and day-of-week fields. User crontabs can be edited with `crontab -e`; system schedules may be in `/etc/crontab`, `/etc/cron.*` or `/etc/cron.d/`. Cron uses a limited environment and often a different working directory.

Use absolute paths, redirect output, define a safe PATH, quote arguments, prevent overlapping runs and log outcomes. Check file ownership and permissions for every script and parent directory. systemd timers provide an alternative with dependencies, logging and service sandboxing.

## Environment variables and secrets

Environment variables configure processes, e.g. `PATH`, `HOME`, `LANG`, proxy variables and application settings. They may be inherited, logged, exposed through process inspection or crash dumps. Do not treat environment variables as a secret vault. Use secret managers, restricted files or short-lived credentials with controlled access.

## Updates and vulnerability management

Patch operating systems, kernels, packages, firmware and application dependencies. Identify affected versions from vendor advisories and distribution security trackers. Test updates, maintain backups/rollback, prioritise exploitable exposure and verify installed package versions. An update command is not proof that every component is patched.
