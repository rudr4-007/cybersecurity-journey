# Python Operating-System Interfaces, Subprocesses and Concurrency

## Filesystem and OS interfaces

Use `pathlib` for paths, `os` for environment/process utilities, `shutil` for high-level file operations and `stat` for metadata. Treat paths as untrusted input when they arrive from users. Avoid path traversal by resolving against an allowed root and verifying the result remains within that root. Symlink races and TOCTOU (time-of-check-to-time-of-use) errors need careful design.

## Subprocess safely

```python
import subprocess

result = subprocess.run(
    ['ip', 'addr'],
    check=True,
    capture_output=True,
    text=True,
    timeout=5,
)
print(result.stdout)
```

Prefer argument lists and `shell=False`. Avoid `shell=True` with untrusted input; shell metacharacters can change command meaning. Set a timeout, capture output with size limits where possible, run with least privilege, use a controlled environment and handle `CalledProcessError`, `TimeoutExpired` and missing executables.

## Threads

Threads share process memory and are useful for I/O-bound work. Shared mutable data requires locks or other synchronisation. Race conditions occur when correctness depends on operation order. Deadlocks can arise from inconsistent lock ordering. Keep critical sections small and avoid blocking while holding locks.

## Multiprocessing

Processes have separate address spaces and can use multiple CPU cores for CPU-bound tasks. Startup method and pickling requirements vary by OS. Protect the main entry point with `if __name__ == '__main__':`. Do not send untrusted pickle data to workers.

## asyncio

Asyncio uses an event loop and cooperative coroutines. `await` yields control; blocking CPU or synchronous I/O in the event loop stalls all tasks. Use asynchronous libraries or offload blocking work. Bound concurrency, set timeouts and handle cancellation.

## Synchronisation primitives

Understand Lock, RLock, Semaphore, Event, Condition, Queue and asyncio equivalents. Use a queue to decouple producers and consumers. Avoid unbounded task creation from external input; impose admission controls and backpressure.

## Resource safety

Use context managers for files, sockets, locks and database transactions. Limit open files, memory, CPU, thread count, recursion and request sizes. Implement graceful shutdown and signal handling. Ensure subprocess trees do not remain orphaned after cancellation.

## Security

Do not run a child process with more privilege than required. Do not inherit secrets unnecessarily. Avoid environment poisoning through unsafe PATH. Validate executable paths; avoid temporary-file races; don't trust filenames; and ensure logs do not include credential-bearing command lines.
