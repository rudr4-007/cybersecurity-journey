# Linux Users, Groups, Ownership and Permissions

## 1. Identity and privilege

Linux uses user IDs (UIDs) and group IDs (GIDs). Every process runs with credentials that influence which files and resources it can access. The `root` account (UID 0) has broad administrative power. Use a normal account for daily work and elevate only for a specific task.

```bash
whoami          # current username
id              # UID, GID and group memberships
getent passwd   # user account database lookup
getent group    # group database lookup
groups          # groups of current user
sudo command    # run one command with elevated privileges
```

Avoid logging in as root for ordinary work. Do not run commands from unknown websites with `sudo` or pipe an unverified download directly into a privileged shell.

## 2. Permission model

For each file/directory, Linux records permissions for **user/owner (u)**, **group (g)** and **other (o)**.

- `r` (read): read a file; for a directory, list names.
- `w` (write): modify a file; for a directory, create/delete/rename entries, subject to other controls.
- `x` (execute): run a file; for a directory, traverse/search it.

```bash
ls -l report.txt
stat report.txt
```

Example `-rwxr-x---`: owner has read/write/execute, group has read/execute, others have no permissions.

## 3. Numeric permissions

Permission bits add up: read = 4, write = 2, execute = 1.

| Number | Permission |
|---:|---|
| 0 | --- |
| 1 | --x |
| 2 | -w- |
| 3 | -wx |
| 4 | r-- |
| 5 | r-x |
| 6 | rw- |
| 7 | rwx |

`chmod 640 file` gives owner `rw-`, group `r--`, others `---`. `chmod 750 script.sh` gives owner `rwx`, group `r-x`, others `---`.

```bash
chmod 640 notes.txt
chmod u+x script.sh
chmod go-rwx private.txt
```

Avoid setting files to `777`; it grants write access to everyone and creates unnecessary risk.

## 4. Ownership and groups

```bash
chown alice report.txt             # change owner (usually needs sudo)
chown alice:developers report.txt  # change owner and group
chgrp developers report.txt        # change group
```

For collaboration, a shared group with carefully selected permissions is safer than world-writable access.

## 5. Special permissions and ACLs

- **setuid:** executable may run with file owner's effective UID.
- **setgid:** executable may run with file group's effective GID; on directories, new entries commonly inherit the directory group.
- **sticky bit:** in a shared writable directory, users generally may delete only their own entries or entries they own/administer (classic `/tmp` use).
- **umask:** masks default permission bits when new files/directories are created.
- **ACLs:** Access Control Lists grant permissions to specific users/groups beyond basic owner/group/other.

Inspect special bits and ACLs, but do not change them on system binaries casually.

## 6. Safe practice and common mistakes

Create a disposable test directory. Test `chmod` on those files and confirm with `ls -l` and `stat`. Do not experiment on `/etc`, `/usr`, system binaries or another user's home directory.

Common mistakes: confusing file and directory execute permissions; using `sudo` when unnecessary; making scripts world-writable; assuming hidden files are protected (a leading dot only hides them in ordinary listings).

## Resources

- [Linux Journey — Permissions](https://linuxjourney.com/lesson/file-permissions)
- [Ubuntu Server Guide](https://documentation.ubuntu.com/server/)
- [`chmod` manual](https://man7.org/linux/man-pages/man1/chmod.1.html)
- [`chown` manual](https://man7.org/linux/man-pages/man1/chown.1.html)
- [`acl` manual](https://man7.org/linux/man-pages/man5/acl.5.html)
