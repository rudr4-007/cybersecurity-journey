# Python Sockets and Network Programming

## Socket model

A socket is an endpoint for communication. TCP sockets are stream-oriented and require a connection; UDP sockets send datagrams. `socket.getaddrinfo()` resolves names and returns candidate addresses. Use timeouts and handle DNS, connection, reset and partial-read errors.

## TCP client

```python
import socket

HOST = '127.0.0.1'  # local lab service only
PORT = 9000

with socket.create_connection((HOST, PORT), timeout=3) as sock:
    sock.sendall(b'hello\n')
    sock.settimeout(3)
    response = sock.recv(4096)
    print(response.decode('utf-8', errors='replace'))
```

`sendall()` loops until all bytes are sent or an error occurs. `recv()` can return fewer bytes than requested and an empty byte string indicates peer closure. TCP does not preserve application messages; define framing (fixed length, length prefix or delimiter) and enforce maximum message size.

## TCP server (loopback lab)

```python
import socket

with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as server:
    server.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
    server.bind(('127.0.0.1', 9000))
    server.listen(5)
    conn, address = server.accept()
    with conn:
        conn.settimeout(3)
        data = conn.recv(1024)
        conn.sendall(b'ack: ' + data[:256])
```

Bind to loopback for local experiments. For deployed services, define interface exposure, authentication, TLS, access control, concurrency limits, logging, timeouts and graceful shutdown.

## UDP

```python
import socket
with socket.socket(socket.AF_INET, socket.SOCK_DGRAM) as sock:
    sock.settimeout(2)
    sock.sendto(b'hello', ('127.0.0.1', 9001))
    data, peer = sock.recvfrom(2048)
```

UDP datagrams may be lost, duplicated or reordered. Applications must handle reliability and authentication if required. Never trust the source IP as user identity.

## Scanning concepts

A port inventory tool for owned lab systems must: accept only explicitly configured targets; limit concurrency and rate; use timeouts; distinguish open/closed/filtered/unknown; avoid treating a timeout as a definitive state; handle IPv4/IPv6; resolve names carefully; log scope; and support cancellation. A scanner is not proof that a vulnerability exists. Service detection can be inaccurate and can affect fragile systems.

## Concurrency

Threading is useful for I/O-bound sockets; asyncio supports many concurrent network operations with cooperative scheduling; multiprocessing is appropriate for CPU-bound workloads. Bound concurrent tasks with semaphores/queues. Set per-connection and global timeouts. Handle cancellation and ensure sockets close on exceptions.

## TLS

Use `ssl.create_default_context()` for client connections so certificate validation and hostname checks are enabled. Do not use `_create_unverified_context()` in production. Server contexts should load trusted certificate/key files with strict permissions and current TLS policy.

## Common problems

- Connection refused: host reachable but no listener or active reject.
- Timeout: packet filtering, route, overloaded endpoint, silent drop or wrong address.
- DNS failure: resolver configuration, records, network or DNSSEC issue.
- Address family mismatch: IPv4/IPv6 selection.
- Partial protocol reads: framing/stream assumption bug.
- Resource exhaustion: too many sockets, threads, file descriptors or pending tasks.

## Security

Do not build covert tunnels, scanners or brute-force services for third-party targets. Keep tools transparent, rate-limited and narrowly scoped. Do not log payload secrets. Authenticate peers; validate certificates; handle malformed inputs; and avoid unsafe `pickle` or other executable deserialisation over sockets.
