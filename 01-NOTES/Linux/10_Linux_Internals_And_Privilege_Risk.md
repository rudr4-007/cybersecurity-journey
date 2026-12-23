# Linux Internals, Capabilities, Namespaces and Privilege-Risk Review

## Kernel and process boundary

User applications run with limited privilege. System calls enter the kernel to request operations. Kernel mode has broad system authority; user mode is constrained by process credentials, namespaces, capabilities, seccomp and mandatory access control. A kernel vulnerability can have system-wide impact, so patching and reducing attack surface matter.

## Capabilities

Linux capabilities split traditional root privileges into discrete rights (for example binding low ports, changing network configuration or bypassing some file checks). `getcap -r /usr/bin` can inventory capabilities on an owned system; output must be reviewed against the package baseline. Avoid granting broad capabilities to application binaries.

## Namespaces and containers

Namespaces isolate views of process IDs, mounts, networking, IPC, hostnames and users. Cgroups control resource usage. Containers share the host kernel, so they are not equivalent to separate virtual machines. Privileged containers, host mounts, Docker socket access, excessive capabilities and weak seccomp/AppArmor settings can undermine isolation.

## Linux privilege-escalation concepts (defensive framing)

Privilege escalation occurs when a user or process obtains authority beyond intended policy. Root causes include:
- excessive sudo rights or unsafe command wildcards;
- writable executables, libraries, service units or PATH directories used by privileged processes;
- insecure cron/systemd jobs and scripts;
- exposed credentials, backups, tokens or SSH keys;
- SUID/SGID binaries with unsafe behaviour;
- unnecessary capabilities;
- kernel or service vulnerabilities;
- container misconfiguration or exposed management sockets;
- weak file permissions and unsafe temporary-file handling.

Defensive audit questions: who can write this file? Which user runs the service? Is PATH absolute and controlled? Are arguments validated? Are secrets accessible to the process? Is the component patched? Is a privilege needed at all? Does the service run with `NoNewPrivileges`, filesystem restrictions, syscall filters or constrained capabilities where possible?

## Diagnostic commands

```bash
id
sudo -l
find / -xdev -type f -perm -4000 -ls 2>/dev/null
getcap -r /usr/bin /usr/local/bin 2>/dev/null
systemctl list-timers --all
find /etc/cron* -type f -ls
ps -eo user,pid,ppid,cmd --sort=user
```

Run only as an administrator or in an authorised security audit. These commands identify candidates, not automatically vulnerabilities. Validate ownership, package origin, intended behaviour and configuration before changing anything.

## Kernel observability

`strace` traces system calls; `ltrace` may trace library calls; eBPF tools can observe kernel events with low overhead when properly configured. Auditd records selected system events. Use observability tools with performance, privacy and data-retention considerations.

## Safe remediation

Patch affected components; remove unnecessary privileges; correct ownership and permissions; use absolute paths; isolate services; restrict capabilities; apply MAC profiles; protect credentials; and add detection for unexpected execution/privilege changes. Retest functionality and security after changes.
