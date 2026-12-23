# Linux Users, Groups, Permissions, ACLs and Privilege Management

## Identity records

Linux identifies users by UID and groups by GID. `/etc/passwd` maps account names to UID/GID, home directory and shell; password hashes are normally stored in protected `/etc/shadow`. `/etc/group` lists groups. Service accounts should have only required access and generally should not support interactive login.

```bash
id
getent passwd username
getent group groupname
sudo passwd -l username
sudo usermod -aG groupname username
sudo -l
```

`usermod -aG` appends a supplementary group; omitting `-a` can replace the user's other supplementary groups. Group membership normally takes effect in a new login session.

## Mode bits

Each filesystem object has owner, group and other permissions. `r=4`, `w=2`, `x=1`. For a regular file, execute allows running it subject to mount and security controls. For a directory, read lists names, write creates/removes/renames entries, and execute permits traversal/search.

Examples:
- `644`: owner read/write, group/other read.
- `600`: owner only read/write.
- `640`: owner read/write, group read.
- `750`: owner full, group read/execute, others no access.
- `700`: private directory.

```bash
chmod 640 config.ini
chmod u+x deploy.sh
chmod -R o-rwx private/
chown appuser:appgroup /srv/app
```

Recursive changes can break applications. Inspect before and after; do not use broad `chmod -R 777` as a fix.

## Special permission bits

- **setuid (4xxx):** executable may run with file owner's effective UID, subject to OS/mount constraints.
- **setgid (2xxx):** executable may run with file group's effective GID; on directories, new children commonly inherit group.
- **sticky bit (1xxx):** on shared directories, users normally can remove only their own entries or those they own/administer.

Check with `ls -l`, `find / -perm -4000 -type f 2>/dev/null` in an authorised system audit, and review every finding rather than assuming it is vulnerable. Legitimate packages use some setuid binaries.

## ACLs

Access Control Lists add user/group entries beyond the traditional owner/group/other model.

```bash
getfacl file.txt
setfacl -m u:analyst:r-- file.txt
setfacl -m g:auditors:rx /srv/reports
setfacl -x u:analyst file.txt
```

The ACL mask can limit effective permissions for named users/groups. Always inspect `getfacl` output. Default ACLs on a directory can be inherited by new objects.

## sudo and least privilege

`sudo` delegates specific commands with policy defined in sudoers. Use `visudo` to edit configuration safely. Prefer explicit command paths and narrow arguments; avoid broad `NOPASSWD: ALL`. Logs should record administrative actions. `su` changes identity; root is UID 0 and should be used only when necessary.

## umask and file creation

`umask` removes permissions from default creation modes. A common user umask is `022` (new files commonly 644 and directories 755); sensitive environments may choose `027` or `077`. Applications can request their own modes, so verify actual permissions.

## Security review

Look for stale users, shared accounts, unused groups, weak shells, world-writable sensitive paths, unexpected SUID/SGID binaries, unsafe sudo rules, writable service files, exposed home directories, permissive SSH keys and secrets stored in files accessible to other users. Keep identity lifecycle tied to HR/asset processes and review privileged group membership regularly.
