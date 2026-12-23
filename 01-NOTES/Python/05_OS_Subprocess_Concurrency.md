# Python OS Interaction, Subprocesses and Concurrency

## 1. OS interaction

Useful modules include `os`, `pathlib`, `platform`, `shutil`, `subprocess`, `sys`, `tempfile`, `argparse` and `logging`. Use `pathlib` for paths and avoid assumptions about the operating system or installed commands.

## 2. Subprocess safely

```python
import subprocess

result = subprocess.run(
    ["python", "--version"],
    check=True,
    capture_output=True,
    text=True,
    timeout=5,
)
print(result.stdout or result.stderr)
```

Pass an argument list, not a shell command string. Avoid `shell=True` when any input is user-controlled; shell metacharacters can turn data into commands. Validate executable paths and arguments. Set timeouts and handle `CalledProcessError`, `TimeoutExpired` and `OSError`.

## 3. Concurrency options

- Threading: useful for I/O-bound operations; threads share memory.
- Multiprocessing: separate processes, useful for CPU-bound work but with more overhead.
- Asyncio: cooperative concurrency for many I/O operations; requires async-compatible libraries.

Do not add concurrency before a single-threaded version is correct. Respect service rate limits and avoid generating excessive load.

## 4. Scheduling and automation

Learn cron/systemd timers on Linux and Task Scheduler on Windows. Use least privilege, log results and make scripts idempotent where possible. A scheduled script should not depend on an interactive terminal or implicit working directory.

## Resources

- [Python subprocess](https://docs.python.org/3/library/subprocess.html)
- [Python os](https://docs.python.org/3/library/os.html)
- [Python tempfile](https://docs.python.org/3/library/tempfile.html)
- [Python threading](https://docs.python.org/3/library/threading.html)
- [Python asyncio](https://docs.python.org/3/library/asyncio.html)
