# Bash Scripting: Syntax, Robustness and Secure Automation

## Script structure

```bash
#!/usr/bin/env bash
set -Eeuo pipefail
IFS=$'\n\t'

usage() {
  printf 'Usage: %s FILE\n' "${0##*/}" >&2
}

main() {
  [[ $# -eq 1 ]] || { usage; return 2; }
  local file=$1
  [[ -r "$file" ]] || { printf 'Not readable: %s\n' "$file" >&2; return 1; }
  while IFS= read -r line || [[ -n "$line" ]]; do
    printf '%s\n' "$line"
  done < "$file"
}

main "$@"
```

Use `#!/usr/bin/env bash` to locate Bash through PATH, or a fixed interpreter path in controlled systems. `set -e` has exceptions in conditionals, pipelines and command lists; `pipefail` makes pipeline status reflect failure in any command. `-u` errors on unset variables. `-E` propagates ERR traps in more contexts. Strict mode does not replace explicit error handling.

## Variables and quoting

```bash
name='sample value'
printf '%s\n' "$name"
path="${HOME}/logs"
array=(one two 'three words')
printf '%s\n' "${array[@]}"
```

Prefer `"$var"` and `"${array[@]}"`. Unquoted expansion can split words and expand globs. Use `read -r` to avoid backslash interpretation. Use `printf` rather than relying on `echo` option behaviour.

## Conditionals and tests

```bash
if [[ -f "$file" && -r "$file" ]]; then
  printf 'Readable regular file\n'
fi

case "$mode" in
  start|stop|status) ;;
  *) printf 'Invalid mode\n' >&2; exit 2 ;;
esac
```

`[[ ... ]]` is Bash syntax and safer than old `[ ... ]` in many common cases. `-e`, `-f`, `-d`, `-r`, `-w`, `-x`, string `=`, `!=`, `-z`, `-n` and integer comparisons are common tests.

## Loops and functions

```bash
for f in ./*.log; do
  [[ -e "$f" ]] || continue
  printf '%s\n' "$f"
done

for ((i=0; i<5; i++)); do printf '%d\n' "$i"; done

function log() { printf '[%s] %s\n' "$(date -Is)" "$*"; }
```

Use functions to separate validation, work and reporting. Prefer arrays for command arguments rather than building a command string.

## Exit codes and traps

Exit code `0` usually means success; nonzero means failure, with meanings defined by the program. `$?` is the previous command's exit status. `return` exits a function; `exit` exits the shell/script.

```bash
tmp=$(mktemp)
cleanup() { rm -f -- "$tmp"; }
trap cleanup EXIT
trap 'printf "Interrupted\n" >&2; exit 130' INT TERM
```

Temporary files should be created safely with `mktemp`, have restrictive permissions and be cleaned on exit. Avoid predictable temporary filenames in shared directories.

## Command execution safely

Do not use `eval` on untrusted input. Do not construct shell commands from user-controlled strings. Use arrays:

```bash
args=(--format json --output "$output_file")
mytool "${args[@]}"
```

Validate paths and identifiers; use `--` before filenames; avoid glob expansion where not intended; check return codes; quote here-document delimiters when literal content is required.

## Pipelines and process substitution

```bash
producer | consumer
while IFS= read -r item; do
  printf '%s\n' "$item"
done < <(find ./data -type f -print)
```

A pipeline may run elements in subshells depending on shell options; variable changes inside a pipeline loop may not survive. Use process substitution or redirection when required. Process substitution is Bash-specific.

## Here-documents and redirection

```bash
cat <<'EOF' > config.example
literal $HOME is not expanded
EOF
```

`<<'EOF'` prevents expansion. `<<EOF` expands variables and command substitutions. Treat the delimiter and content carefully when generating configuration or SQL.

## Debugging and quality

```bash
bash -n script.sh
shellcheck script.sh
bash -x script.sh
```

`-x` prints expanded commands and can leak secrets; do not enable it in production logs or when secrets are present. ShellCheck identifies common quoting, portability and control-flow problems. Test edge cases: spaces, newlines, empty files, missing arguments, inaccessible paths, unusual filenames and interrupted execution.

## Portability

Bash is not POSIX `sh`. Arrays, `[[ ]]`, process substitution and many expansions are Bash-specific. If a script must run under `/bin/sh`, use POSIX syntax and test with `dash` or target shell. State shell/version dependencies in the script documentation.
