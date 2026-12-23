# TCP, UDP, ICMP and Transport-Layer Behaviour

## Ports and sockets

TCP and UDP ports are 16-bit values from 0 to 65535. IANA classifies ranges as system (0-1023), user (1024-49151) and dynamic/private (49152-65535), although actual OS ephemeral ranges vary. A listening socket binds a local address and port. A connection is distinguished by protocol and source/destination IP and port. A port number alone does not prove which application is listening.

## TCP

TCP is a reliable, ordered, byte-stream transport. It provides sequence numbers, acknowledgements, retransmission, flow control and congestion control. It does not preserve application message boundaries.

### Three-way handshake

1. Client sends SYN with an initial sequence number.
2. Server responds SYN-ACK acknowledging the client sequence and providing its own initial sequence.
3. Client sends ACK; application data can then flow.

Connection close usually uses FIN/ACK exchanges in each direction. RST aborts a connection. TIME_WAIT lets delayed segments expire and protects reuse. SYN backlog exhaustion and floods are availability concerns; SYN cookies and rate controls may help, but capacity and upstream protection matter.

### Reliability and flow control

Sequence numbers order bytes; ACKs acknowledge received data; retransmission handles loss. Receive windows advertise receiver capacity. Congestion control adapts sending rate to network conditions. TCP retransmissions can indicate loss, congestion or path problems. A capture can show retransmissions, duplicate ACKs, window updates and zero-window conditions.

## UDP

UDP is connectionless and message-oriented. It has minimal transport overhead and no built-in delivery, ordering or congestion control comparable to TCP. Applications add reliability where needed. DNS, DHCP, NTP, voice/video and QUIC use UDP in different ways. UDP is not inherently insecure; the application must authenticate messages and handle abuse.

## ICMP and ICMPv6

ICMP carries network control and error information, including echo request/reply, destination unreachable and time exceeded. `ping` uses ICMP echo; `traceroute` commonly relies on TTL/Hop Limit expiration and ICMP time-exceeded responses, although implementations vary. ICMPv6 is essential to IPv6 operation, including Neighbor Discovery and Packet Too Big messages. Blocking all ICMP can break diagnostics and path-MTU discovery.

## Common ports (verify the actual service)

| Port | Typical protocol/service | Notes |
|---:|---|---|
| 20/21 TCP | FTP data/control | Plain FTP is not encrypted |
| 22 TCP | SSH | Secure remote shell when configured well |
| 23 TCP | Telnet | Clear-text; avoid |
| 25 TCP | SMTP relay | Mail transport; modern systems use additional submission ports |
| 53 TCP/UDP | DNS | TCP is used for transfers and large/truncated responses too |
| 67/68 UDP | DHCPv4 server/client | Broadcast and relay behaviour matters |
| 80 TCP | HTTP | Clear-text unless separately protected |
| 110 TCP | POP3 | Secure variant typically uses TLS |
| 123 UDP | NTP | Time integrity is important for logs/authentication |
| 143 TCP | IMAP | Secure variant typically uses TLS |
| 161/162 UDP | SNMP query/trap | Prefer SNMPv3 with authentication/privacy |
| 389 TCP/UDP | LDAP | Use protected LDAP (StartTLS/LDAPS as appropriate) |
| 443 TCP/UDP | HTTPS / HTTP/3 over QUIC | UDP/443 commonly indicates QUIC, not necessarily a specific app |
| 445 TCP | SMB | Restrict exposure; harden signing/authentication |
| 3389 TCP/UDP | RDP | Restrict, harden and monitor |

## Diagnosing transport issues

- `LISTEN`: local process waiting for connections.
- `ESTABLISHED`: connection has completed setup.
- `SYN_SENT`: client awaiting response.
- `SYN_RECV`: server received SYN and is awaiting final ACK.
- `TIME_WAIT`: local endpoint waiting for old segments to expire.
- `CLOSE_WAIT`: peer closed; local application has not closed its socket.

Useful commands:

```bash
ss -lntup
ss -ant
sudo lsof -i -P -n
```

On Windows use `Get-NetTCPConnection`, `netstat -ano` and correlate PID to process.

## Security

Prefer encrypted protocols, certificate validation, secure ciphers and authenticated application protocols. Restrict listeners, rate-limit expensive endpoints, use connection timeouts, handle malformed packets, validate peer identity and monitor anomalous connection patterns. Avoid assuming that a firewall rule alone validates application trust.
