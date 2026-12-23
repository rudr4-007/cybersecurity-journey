# Bash Scripting — From Commands to Automation

## 1. What Bash does

Bash is a shell and scripting language. A script is a text file containing commands executed in sequence. Scripts automate repeatable administration and analysis tasks.

```bash
#!/usr/bin/env bash
set -euo pipefail
printf 'Hello, %s\n' "${USER:-student}"
```

Save as `hello.sh`, then run `chmod u+x hello.sh` and `./hello.sh` (or `bash hello.sh`). The shebang selects the interpreter. `set -euo pipefail` makes many errors fail more visibly, but it is not a replacement for understanding error handling; test scripts carefully.

## 2. Variables and quoting

```bash
name="student"
printf 'Hello %s\n' "$name"
current_dir="$(pwd)"
printf 'Working in %s\n' "$current_dir"
```

Do not put spaces around `=` in assignments. Quote `"$variable"` for most expansions to preserve spaces. Single quotes prevent expansion; double quotes allow variable and command substitution. `$(command)` captures output.

## 3. Arguments and exit status

```bash
#!/usr/bin/env bash
set -euo pipefail
if [[ $# -lt 1 ]]; then
  echo "Usage: $0 <file>" >&2
  exit 2
fi
input_file="$1"
if [[ ! -f "$input_file" ]]; then
  echo "File not found: $input_file" >&2
  exit 1
fi
wc -l -- "$input_file"
```

`$0` is script name; `$1`, `$2` are positional arguments; `$#` is the count; `"$@"` safely forwards all arguments. Exit code `0` conventionally means success; non-zero indicates an issue.

## 4. Conditions

```bash
if [[ -r "$file" ]]; then
  echo "Readable"
elif [[ -e "$file" ]]; then
  echo "Exists but is not readable"
else
  echo "Does not exist"
fi
```

Useful tests: `-e` exists, `-f` regular file, `-d` directory, `-r` readable, `-w` writable, `-x` executable, `-z` empty string, `-n` non-empty string.

## 5. Loops and arrays

```bash
for item in Linux Networking Python; do
  printf 'Topic: %s\n' "$item"
done

count=1
while [[ "$count" -le 3 ]]; do
  echo "$count"
  ((count += 1))
done

files=("notes 1.md" "notes 2.md")
for f in "${files[@]}"; do printf '%s\n' "$f"; done
```

## 6. Functions

```bash
log_info() {
  printf '[INFO] %s\n' "$*"
}
log_info "Starting local report"
```

## 7. Safe scripting principles

- Quote variables unless deliberate word splitting/globbing is needed.
- Validate paths and arguments.
- Avoid `eval`.
- Avoid `sudo` inside scripts unless clearly necessary.
- Never build shell commands from untrusted input.
- Use `mktemp -d` for temporary directories and clean them carefully.
- Log actions/errors, not secrets.
- Use ShellCheck.

## 8. Shell concepts to know

`PATH` directories; aliases; functions; environment variables; foreground/background jobs; here-documents; process substitution; command substitution; exit codes; signals; traps.

## Practice project

Write `system_report.sh` that prints date, hostname, user, kernel version, disk usage and memory summary. It must check required commands, handle missing tools and avoid changing settings.

## Resources

- [GNU Bash Reference Manual](https://www.gnu.org/software/bash/manual/bash.html)
- [ShellCheck](https://www.shellcheck.net/)
- [Learn X in Y Minutes — Bash](https://learnxinyminutes.com/docs/bash/)
- [OverTheWire Bandit](https://overthewire.org/wargames/bandit/)
