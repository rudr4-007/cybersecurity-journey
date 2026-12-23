# Linux Processes, Signals, Services and systemd

## Process model

A process is a running program with a virtual address space and kernel-managed resources. A process can create children with `fork()` and replace its program image with `execve()`. Threads share a process address space but have separate execution state. PID identifies a process; PPID identifies its parent. PID 1 is the init/system manager in most modern distributions.

```bash
ps -eo pid,ppid,user,stat,etime,cmd --sort=-%cpu | head
pgrep -a nginx
pstree -ap
lsof -p <pid>
```

## Signals and job control

Signals notify processes of events. Common signals: HUP (1), INT (2), QUIT (3), KILL (9), TERM (15), STOP (19 on common Linux architectures), CONT (18). Prefer TERM and allow graceful cleanup; KILL cannot be caught or handled and should be a last resort. Signal numbering can differ by platform.

```bash
kill -TERM <pid>
kill -HUP <pid>
jobs
bg %1
fg %1
nohup command >/tmp/command.log 2>&1 &
```

`&` backgrounds a command; `Ctrl-C` sends an interrupt to the foreground process group. `nice` and `renice` influence scheduling priority, not security privilege.

## systemd

systemd is an init and service manager. Units include service, socket, timer, mount, target, path and slice. Unit files define execution, dependencies, restart policies, environment, users, sandboxing and resource controls.

```bash
systemctl status ssh
systemctl is-enabled ssh
systemctl list-units --type=service
sudo systemctl start ssh
sudo systemctl stop ssh
sudo systemctl restart ssh
sudo systemctl enable --now ssh
sudo systemctl disable --now unused.service
systemctl cat ssh
```

Use `systemctl daemon-reload` after changing unit files. Review unit `ExecStart`, user, group, writable paths, capabilities, environment files and restart policy. `systemd-analyze security service.service` can provide a sandboxing exposure score, but it is not a full security audit.

## Logs

`journalctl` reads the systemd journal:

```bash
journalctl -b
journalctl -u ssh --since '1 hour ago'
journalctl -p warning..alert
journalctl --disk-usage
```

Persistent journal configuration and traditional files such as `/var/log/auth.log` or `/var/log/secure` vary by distribution. Centralise logs and protect them from tampering.

## Resource control

`ulimit` controls per-shell resource limits; cgroups control CPU, memory, I/O and process groups; systemd slices/scopes may manage cgroups. Resource exhaustion can affect availability. Use quotas, limits, monitoring and safe application timeouts.

## Open files and sockets

Linux exposes file descriptors for files, pipes, sockets and other objects. `/proc/<pid>/fd` provides links to descriptors subject to permissions. `lsof`, `ss` and `/proc` help associate listeners/connections with processes. A listening socket should be tied to a known service and reachable network interface.

## Security implications

Review unexpected processes, parent/child chains, command lines, listening ports, writable executables, service override files, systemd timers, cron entries and privileged capabilities. Investigate before terminating suspected malware; preserve volatile evidence if incident response is required.
