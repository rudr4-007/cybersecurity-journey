# Linux Text Processing, Pipes and Redirection

Text processing is central to administration, log review and security monitoring.

## 1. Standard streams

Programs normally use `stdin` (file descriptor 0) for input, `stdout` (1) for normal output and `stderr` (2) for errors.

```bash
command > output.txt       # redirect stdout, overwrite
command >> output.txt      # append stdout
command 2> errors.txt     # redirect stderr
command >all.txt 2>&1     # redirect stdout and stderr together
command < input.txt       # read stdin from file
```

`>` overwrites its destination. Use `>>` to append.

## 2. Pipes

A pipe sends one program's stdout to another program's stdin.

```bash
ps aux | less
cat sample.log | grep 'ERROR'
grep 'ERROR' sample.log | wc -l
```

For a simple single-file search, `grep 'ERROR' sample.log` is more efficient than `cat sample.log | grep 'ERROR'`.

## 3. Core text utilities

```bash
grep -n 'failed' auth.log       # matches with line numbers
grep -i 'warning' app.log      # case-insensitive
grep -Rni 'TODO' ./project     # recursive search in your own project
cut -d, -f1 simple.csv         # first field in simple comma-separated rows
sort names.txt                 # sort lines
sort names.txt | uniq -c       # count adjacent duplicate lines
wc -l file.txt                 # count lines
tr '[:lower:]' '[:upper:]'     # convert case
sed -n '1,20p' file.txt         # print line range
awk '{print $1}' access.log    # first whitespace-delimited field
```

`cut -d,` is not a full CSV parser; quoted commas require a CSV-aware tool such as Python's `csv` module.

## 4. Useful pipelines

```bash
# Count errors in a sample log
grep -i 'error' application.log | wc -l

# Top source addresses in a simplified sample access log
awk '{print $1}' sample-access.log | sort | uniq -c | sort -nr | head

# Recent warnings
tail -n 500 sample.log | grep -i 'warning'
```

Use these only on data you own or are authorised to review. Inspect the log format before assuming column positions.

## 5. xargs and safe filenames

`xargs` converts input into command arguments. Filenames can contain spaces and unusual characters, so prefer null-delimited pipelines:

```bash
find . -type f -name '*.tmp' -print0 | xargs -0 -r file
```

Do not combine untrusted input with destructive commands. Preview files first.

## Practice

Create a fictional `auth.log`. Extract failed logins, count them, group by username and write a brief interpretation. Do not use real credentials or publish real authentication logs.

## Resources

- [GNU grep manual](https://www.gnu.org/software/grep/manual/grep.html)
- [GNU sed manual](https://www.gnu.org/software/sed/manual/sed.html)
- [GNU awk manual](https://www.gnu.org/software/gawk/manual/gawk.html)
- [GNU Coreutils manual](https://www.gnu.org/software/coreutils/manual/coreutils.html)
