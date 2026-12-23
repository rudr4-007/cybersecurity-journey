# Linux Terminal, Core Commands and Text Processing

## Navigation and files

```bash
pwd
ls -lah
cd /var/log
cd -
mkdir -p ~/lab/logs
cp source.txt backup.txt
mv old.txt new.txt
rm -- file.txt
rmdir empty-dir
ln -s /path/target shortcut
```

`rm` does not normally use a recycle bin. Confirm the current directory and target before deletion. Quote paths with spaces, use `--` before filenames that might begin with `-`, and avoid `rm -rf` on variables or unverified paths.

## Viewing and inspecting

```bash
cat file.txt
less file.txt
head -n 20 file.txt
tail -n 50 file.txt
tail -f /var/log/syslog
wc -l file.txt
file suspicious.bin
stat file.txt
xxd -l 64 file.bin
od -An -tx1 -N32 file.bin
```

`cat` is ideal for short text; `less` for paging; `xxd` and `od` for bytes. Binary files should not be assumed to be printable text.

## Finding and searching

```bash
find ~/lab -type f -name '*.log'
find /var/log -type f -mtime -1
find . -type f -size +10M
grep -n 'ERROR' app.log
grep -Rni --include='*.conf' 'password' /etc
rg -n 'failed login' ./logs
```

Use appropriate permissions and avoid dumping secrets to terminals or logs. `grep -E` enables extended regular expressions; `grep -F` treats patterns literally.

## Redirection and pipelines

- `>` redirects stdout and overwrites a file.
- `>>` appends stdout.
- `2>` redirects stderr.
- `2>&1` sends stderr to the current stdout target.
- `|` pipes stdout to another process.
- `tee` duplicates output to terminal and file.

```bash
command >output.txt 2>errors.txt
command >>activity.log
command 2>&1 | tee combined.log
journalctl -u ssh | grep -i failed | sort | uniq -c
```

Quoting matters: single quotes preserve literal characters; double quotes allow variable/command expansion; unquoted variables undergo word splitting and glob expansion. Prefer `"$variable"` in shell scripts.

## Text processing

```bash
cut -d: -f1 /etc/passwd
sort names.txt | uniq -c
awk -F: '{print $1, $3}' /etc/passwd
sed -n '1,30p' file.txt
tr '[:lower:]' '[:upper:]' < input.txt
paste a.txt b.txt
comm -12 <(sort a.txt) <(sort b.txt)
```

`awk` processes records and fields; `sed` performs stream editing; `cut` extracts delimited fields. Delimiter-based parsing is not a substitute for a real CSV/JSON parser where escaping and quoting rules exist.

## Permissions and ownership commands

```bash
id
whoami
groups
chmod 640 secret.txt
chmod u+x script.sh
chown user:group file.txt
umask
```

Understand numeric modes: read=4, write=2, execute=1 for owner/group/other. Directory execute means traverse/search; directory read allows listing names. See the dedicated permissions note for ACLs and special bits.

## Process and system inspection

```bash
ps aux
pgrep -a ssh
htop
top
free -h
uptime
uname -a
lscpu
lsmem
```

Do not kill a process solely because its name is unfamiliar. Identify executable path, owner, parent process, start time, command line, open files and service ownership.

## Archives and hashes

```bash
tar -czf logs.tar.gz logs/
tar -tzf logs.tar.gz
sha256sum file.iso
sha256sum -c SHA256SUMS
```

A hash verifies whether bytes match a known digest; it does not prove the content is safe or authentic unless the expected digest came from a trusted channel and is itself protected.

## Help and package ownership

```bash
man grep
grep --help
apropos network
whereis ssh
type -a python
```

Use the installed manual for version-specific options. A command may differ between GNU, BSD and BusyBox implementations.
