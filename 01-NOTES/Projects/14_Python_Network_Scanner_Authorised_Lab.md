# Project: Python Network Scanner for an Explicitly Authorised Lab

## Purpose

Build a small TCP service-availability inventory tool to understand sockets, timeouts, concurrency and network state. It is not a stealth scanner, exploit tool or Internet-wide discovery tool.

## Scope enforcement

Require an explicit allowlist of exact IP addresses or hostnames and an operator confirmation. Default to loopback targets. Reject broad public ranges, multicast, broadcast and link-local targets unless explicitly configured for a dedicated lab. Record scope and timestamp in every output. Add a maximum target count, port count, worker count and request rate. Provide a stop/cancel switch.

## Scan semantics

A successful TCP connect means the handshake completed. Connection refused usually indicates a reachable host actively rejected or had no listener. Timeout means inconclusive: filtering, route failure, host load or packet loss may be responsible. A port scanner cannot prove a vulnerability or identify all UDP services.

## Architecture

- Parse config and validate allowlist.
- Resolve only approved names and record resolved addresses.
- Create a bounded worker pool/semaphore.
- For each approved host/port, attempt a socket connection with a short timeout.
- Record state, latency, error class and time.
- Close sockets in all code paths.
- Export JSON/CSV with tool version and scope.

## Safe implementation sketch

```python
import socket
from dataclasses import dataclass

@dataclass
class Result:
    host: str
    port: int
    state: str
    detail: str = ''

def check_tcp(host: str, port: int, timeout: float = 1.0) -> Result:
    if not (1 <= port <= 65535):
        raise ValueError('port out of range')
    try:
        with socket.create_connection((host, port), timeout=timeout):
            return Result(host, port, 'open')
    except ConnectionRefusedError:
        return Result(host, port, 'closed-or-rejected')
    except TimeoutError:
        return Result(host, port, 'filtered-or-timeout')
    except OSError as exc:
        return Result(host, port, 'error', type(exc).__name__)
```

This function should only be called for configured, approved lab endpoints. Add rate control and bounded concurrency before extending it.

## Security and quality

Do not add stealth, evasion, payloads or credential attempts. Protect output because asset inventories can be sensitive. Test loopback services, closed ports, firewall drops, IPv6, DNS errors, cancellation and resource exhaustion. Compare results with local `ss` and Nmap in a lab.
