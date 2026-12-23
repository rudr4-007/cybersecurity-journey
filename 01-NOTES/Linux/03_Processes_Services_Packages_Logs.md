# Processes, Services, Packages and Logs

## 1. Processes and jobs

A process is a running program with a process ID (PID), memory, open resources and credentials. A parent process can create child processes. The kernel schedules processes/threads to use CPU time.

```bash
ps aux                  # process snapshot (common procps syntax)
top                     # interactive process view
pgrep ssh               # find PIDs by name
pstree -p               # process tree, if installed
kill -TERM <PID>        # request graceful termination
kill -KILL <PID>        # force termination; use only if necessary
```

`kill` sends a signal. `SIGTERM` asks a process to stop cleanly; `SIGKILL` cannot be caught or handled and may leave temporary state behind.

- `Ctrl+C` sends an interrupt to the foreground process.
- `Ctrl+Z` suspends the foreground job in many shells.
- `command &` starts a command in the background.
- `jobs`, `fg` and `bg` manage shell jobs.

## 2. Services and systemd

A service is a background process managed by an init/service manager. Many current distributions use systemd.

```bash
systemctl status ssh
systemctl list-units --type=service
sudo systemctl start ssh
sudo systemctl stop ssh
sudo systemctl restart ssh
sudo systemctl enable ssh       # start at boot
sudo systemctl disable ssh
```

Check what a service does before enabling it. Do not disable core services at random.

## 3. Package management

Debian/Ubuntu/Kali generally use APT and `.deb` packages. Fedora uses DNF/RPM; Arch uses pacman.

```bash
sudo apt update                 # refresh package index
apt search wireshark            # search packages
apt show wireshark              # package details
sudo apt install wireshark      # install from configured repositories
sudo apt upgrade                # upgrade installed packages
sudo apt remove package-name    # remove package
sudo apt autoremove             # review proposed removals first
```

`apt update` refreshes package metadata; it does not itself upgrade installed software. Prefer trusted distribution repositories. Do not add random repositories or run curl-piped installers without checking source and integrity.

## 4. Logs and journal

Logs support troubleshooting, monitoring and incident investigation. Common locations include `/var/log`, application directories and the systemd journal.

```bash
journalctl -b                  # current boot
journalctl -u ssh              # service logs
journalctl -p warning          # warning and higher priority
journalctl --since '1 hour ago'
sudo tail -f /var/log/syslog   # if present on this distribution
```

Log names/locations vary. Understand timestamps, host, process, severity and event fields. Preserve original evidence during an investigation; do not alter/delete logs.

## 5. Resource troubleshooting

```bash
uptime
free -h
df -h
du -sh /var/log
ss -tulpen
```

Use evidence before restarting services. Record timestamps, errors and actions taken.

## Practice

1. Inspect the process list and identify your terminal and shell.
2. Inspect one service installed on your own machine.
3. Read the last 50 lines of a relevant log.
4. Explain the difference between a process and a service.
5. Update packages on a disposable learning VM after reviewing the package manager output.

## Resources

- [systemd documentation](https://systemd.io/)
- [journalctl manual](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html)
- [Ubuntu Server Guide](https://documentation.ubuntu.com/server/)
- [APT User's Guide](https://www.debian.org/doc/manuals/apt-guide/)
