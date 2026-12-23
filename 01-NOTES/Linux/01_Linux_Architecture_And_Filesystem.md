# Linux Architecture, Distributions and Filesystem

## Linux architecture

Linux is a kernel used with user-space libraries, utilities, services and package systems. A distribution combines a kernel, init system, package repositories, desktop/server defaults and support policies. Common families include Debian/Ubuntu and Fedora/RHEL-derived distributions. Kali and Parrot are security-focused distributions; they are tool collections on top of Linux, not replacements for understanding the OS.

The kernel manages processes, memory, scheduling, device drivers, filesystems, networking, security interfaces and system calls. User processes request kernel services through system calls, commonly mediated by libc wrappers. A shell is an ordinary user-space program that interprets commands.

## Filesystem hierarchy

Linux presents a single directory tree rooted at `/`. Common directories:

- `/`: root of filesystem hierarchy.
- `/etc`: system-wide configuration.
- `/home`: user home directories.
- `/root`: root user's home.
- `/var`: changing data: logs, caches, spool, databases.
- `/var/log`: logs, depending on distribution.
- `/usr`: user-space programs, libraries and shared read-only data.
- `/bin`, `/sbin`, `/lib`: compatibility/merged-usr paths vary by distribution.
- `/opt`: optional third-party software.
- `/tmp`: temporary files; often cleaned on reboot.
- `/run`: volatile runtime state.
- `/proc`: process and kernel information pseudo-filesystem.
- `/sys`: device/kernel object model pseudo-filesystem.
- `/dev`: device nodes.
- `/mnt`, `/media`: mount points.

A path beginning `/` is absolute. A relative path is resolved from the current working directory. `.` means current directory and `..` means parent. Symbolic links refer to pathnames; hard links refer to the same inode within a filesystem, subject to filesystem rules.

## Files, inodes and mounts

A directory maps names to inode references. An inode stores metadata and references to data blocks; it does not normally store the filename. File types include regular file, directory, symlink, block/character device, FIFO and socket. Filesystems include ext4, XFS, Btrfs, FAT/exFAT and network filesystems. Mounting attaches another filesystem to a directory in the tree.

Useful inspection:

```bash
lsblk -f
df -hT
du -sh ~/Downloads
findmnt
stat file.txt
file file.txt
readlink -f some-link
```

## Boot process overview

Firmware (BIOS/UEFI) initialises hardware and selects a boot device. A bootloader such as GRUB loads the Linux kernel and initramfs. The kernel initialises memory/devices and mounts the root filesystem, then starts PID 1 (usually systemd). systemd starts targets and services according to dependencies. Secure Boot can verify signed boot components but does not guarantee the running OS is free of compromise.

## Shell, terminal and environment

A terminal emulator presents input/output; a shell parses commands. Environment variables are inherited by child processes. `PATH` lists directories searched for executables. Dotfiles such as `.bashrc`, `.profile` and `.bash_profile` differ by shell and login/interactive behaviour. Avoid storing secrets in shell history or environment variables where process inspection may expose them.

```bash
printf '%s\n' "$SHELL" "$PATH"
env | sort
which python3
command -v ssh
```

## Distributions

- **Ubuntu:** general-purpose desktop/server; APT and systemd commonly used.
- **Kali Linux:** penetration-testing distribution; use in a lab or authorised engagement.
- **Parrot Security:** security-focused distribution with privacy/development/security tools.
- **Debian:** stable general-purpose distribution.
- **Fedora/RHEL family:** RPM/DNF ecosystem, SELinux often central.

Learn package verification, updates, service configuration and user management on a general Linux distribution. Security distributions may include tools that are unnecessary on a daily workstation.

## System calls and procfs

System calls are the controlled interface between user space and kernel functions. Examples include `open`, `read`, `write`, `fork`, `execve`, `mmap`, `socket` and `connect`. `/proc` exposes process metadata and kernel settings; access is permission-controlled and may be restricted by hardening options. `strace` can trace system calls of a process you own or administer, useful for debugging and security analysis.
