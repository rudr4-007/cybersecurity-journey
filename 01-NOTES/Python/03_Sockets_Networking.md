# Python Sockets and Network Programming

## 1. What a socket is

A socket is an API for network communication. TCP sockets provide a byte stream; UDP sockets send/receive datagrams. An endpoint is associated with an address family, IP address, port and transport protocol.

## 2. Resolve a hostname

```python
import socket

host = "example.com"
try:
    for family, socktype, proto, canonname, sockaddr in socket.getaddrinfo(
        host, 443, type=socket.SOCK_STREAM
    ):
        print(f"{host} -> {sockaddr[0]}")
except socket.gaierror as exc:
    print(f"DNS resolution failed: {exc}")
```

## 3. Connect to a known lab service

```python
import socket

host = "127.0.0.1"  # loopback only
port = 8000
try:
    with socket.create_connection((host, port), timeout=3):
        print("Connected to local lab service")
except OSError as exc:
    print(f"Connection failed: {exc}")
```

A timeout prevents waiting indefinitely. A successful TCP connection means the connection was accepted; it does not identify the application or prove the service is secure.

## 4. TCP server concepts

A server creates a socket, binds it to a local address/port, listens, accepts a client and exchanges bytes. For beginner practice, bind to `127.0.0.1` so the service is accessible only from the same machine. Do not expose an experimental server publicly.

## 5. UDP concepts

UDP uses `sendto()` and `recvfrom()` rather than connection-oriented `accept()`. Datagrams can be lost, duplicated or reordered. Applications must handle these conditions if reliability is required.

## 6. Engineering details

- TCP is a stream: one `recv()` does not necessarily return one full application message.
- Define framing (length prefix, delimiter or structured protocol).
- Validate message length and content.
- Use timeouts and `with` context managers.
- Handle partial reads/writes.
- Use TLS for sensitive traffic; do not invent encryption.
- Keep test clients within your own lab or written scope.

## 7. Related modules

`socket`, `ssl`, `ipaddress`, `selectors`, `asyncio`, `http.server` (for simple local demos) and third-party libraries when justified. Learn the standard library first.

## Resources

- [Python socket](https://docs.python.org/3/library/socket.html)
- [Python ssl](https://docs.python.org/3/library/ssl.html)
- [Beej's Guide to Network Programming](https://beej.us/guide/bgnet/)
- [Python ipaddress](https://docs.python.org/3/library/ipaddress.html)
