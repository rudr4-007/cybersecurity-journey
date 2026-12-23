# Linux Terminal, Filesystem and Core Commands

## 1. Paths and navigation

Linux has one directory tree rooted at `/`. A path beginning with `/` is **absolute**; one starting from your current directory is **relative**.

- `/home/student/notes.md` — absolute path.
- `notes.md` — relative path.
- `.` — current directory; `..` — parent directory; `~` — home directory.

```bash
pwd                 # print current working directory
ls                  # list names
ls -la              # include hidden files and details
cd /etc             # change directory
cd ..               # parent directory
cd ~                # home directory
```

## 2. Create, inspect, copy, move and remove

```bash
mkdir notes                         # create directory
mkdir -p projects/python/labs       # create nested directories
touch example.txt                   # create empty file/update timestamp
cp source.txt backup.txt            # copy a file
cp -r folder folder-backup          # copy a directory recursively
mv old.txt new.txt                  # rename/move
rm file.txt                         # remove a file
rmdir empty-folder                  # remove an empty directory
```

`rm` can permanently remove files. Avoid `rm -rf` unless you have checked the exact path and understand the effect. Never paste a destructive command from a tutorial without inspecting it.

## 3. Read files and identify file types

```bash
cat notes.txt          # print whole file
less notes.txt         # scroll; press q to quit
head -n 20 notes.txt   # first 20 lines
tail -n 20 notes.txt   # last 20 lines
tail -f app.log        # follow appended lines; Ctrl+C to stop
file unknown.bin       # identify likely file format
wc -l notes.txt        # count lines
```

Linux does not rely on extensions alone to determine file type; `file` inspects content signatures and metadata.

## 4. Help and discovery

```bash
command --help
man command
whatis command
apropos network
which python3
type cd
history
```

Manual pages have sections: `man 5 passwd` describes a file format; `man 1 passwd` describes a command where available.

## 5. Globs and quoting

- `*.txt` — names ending in `.txt`.
- `file?.txt` — one character in place of `?`.
- `[ab]*` — names beginning with `a` or `b`.
- Single quotes preserve literal characters: `'*.txt'` is not expanded.
- Double quotes allow variable/command substitution but preserve spaces: `"$HOME/My Notes"`.

Quote paths that may contain spaces. Use `--` before a filename that starts with a hyphen, e.g. `rm -- -strange-name`.

## 6. Filesystem landmarks

| Path | Typical purpose |
|---|---|
| `/` | filesystem root |
| `/home` | user home directories |
| `/root` | root user's home |
| `/etc` | system-wide configuration |
| `/var` | variable data and logs |
| `/var/log` | many system/application logs |
| `/tmp` | temporary files (often cleared) |
| `/usr` | user-space programs and libraries |
| `/dev` | device nodes |
| `/proc` | virtual process/kernel information |
| `/sys` | device and kernel interfaces |
| `/mnt`, `/media` | mount points |

Layouts can vary by distribution.

## 7. Search files and text

```bash
find ~/projects -type f -name '*.py'
find . -type d -name 'logs'
grep -n 'ERROR' app.log
grep -Rni 'TODO' ./project
```

Only search data you own or are authorised to inspect. Searching your own repository for accidentally committed secrets is useful; do not rummage through another person's files.

## 8. Environment and disk information

```bash
echo "$HOME"
env | sort
whoami
hostname
uname -a
df -h
du -sh ~/projects
free -h
lsblk
```

`df` reports filesystem capacity; `du` estimates directory/file usage; `lsblk` lists block devices. Do not format or partition a device unless you have positively identified it.

## Practice

1. Create `~/cyber-labs/linux/week1`.
2. Create `commands.txt` and write five commands into it.
3. Use `less`, `head`, `tail`, `wc` and `file` on it.
4. Find all `.txt` files under your lab directory.
5. Explain the output of `pwd`, `ls -la`, `df -h` and `du -sh`.

## Resources

- [Linux Journey — Command Line](https://linuxjourney.com/)
- [GNU Coreutils manual](https://www.gnu.org/software/coreutils/manual/coreutils.html)
- [Ubuntu — Using the Terminal](https://help.ubuntu.com/community/UsingTheTerminal)
- [OverTheWire Bandit](https://overthewire.org/wargames/bandit/)
