# TCP, UDP, ICMP, Ports and Transport Concepts

## 1. Ports

A port identifies a transport-layer endpoint on a host. A connection is commonly identified by protocol plus source/destination IPs and ports (a 5-tuple). Ports 0–65535 are available; common service assignments are conventions, not proof of what is actually running.

| Port | Protocol/service | Notes |
|---:|---|---|
| 20/21 | FTP data/control | Legacy clear text unless protected variant used |
| 22 | SSH | Encrypted remote administration |
| 23 | Telnet | Clear text; avoid for secure administration |
| 25 | SMTP | Mail transfer |
| 53 | DNS | UDP and TCP |
| 67/68 | DHCPv4 | Server/client |
| 80 | HTTP | Clear-text web transport |
| 110 | POP3 | Mail retrieval; secure variants exist |
| 123 | NTP | Time synchronisation |
| 143 | IMAP | Mail access; secure variants exist |
| 161/162 | SNMP | Network management/traps |
| 389 | LDAP | Directory protocol; secure options exist |
| 443 | HTTPS | HTTP over TLS |
| 445 | SMB | Windows file/printer sharing |
| 465/587 | SMTP TLS/submission | Exact use depends on configuration |
| 636 | LDAPS | LDAP over TLS |
| 993/995 | IMAPS/POP3S | Mail over TLS |
| 1433 | MS SQL Server | Database service |
| 3306 | MySQL | Database service |
| 3389 | RDP | Remote Desktop |
| 5432 | PostgreSQL | Database service |
| 5985/5986 | WinRM | Windows remote management |

## 2. TCP

TCP is connection-oriented and provides reliable, ordered byte-stream delivery. It includes sequence/acknowledgement numbers, retransmission, flow control and congestion control.

Three-way handshake:
1. Client → server: SYN.
2. Server → client: SYN-ACK.
3. Client → server: ACK.

Connection termination commonly involves FIN/ACK exchanges; RST aborts a connection. TCP does not preserve application message boundaries: applications define their own framing.

## 3. UDP

UDP is connectionless and provides datagrams with minimal transport overhead. It does not provide built-in delivery, ordering or retransmission guarantees. Applications may add reliability. DNS commonly uses UDP for ordinary queries but can use TCP for large responses and other cases.

## 4. ICMP

ICMP communicates network-layer errors and diagnostics. `ping` commonly uses ICMP Echo Request/Reply. Traceroute methods use TTL/hop-limit expiry and related responses. Firewalls may filter ICMP, so lack of a reply is not proof that a host is unavailable.

## 5. MTU and fragmentation

MTU is the maximum packet size for a link. Oversized packets may be fragmented or require Path MTU Discovery, depending on IP version/settings. Incorrect MTU can cause subtle connectivity issues.

## 6. Inspect your own traffic

```bash
ss -tuln
curl -I https://example.com
ping -c 4 1.1.1.1
```

In Wireshark, inspect `tcp.flags.syn == 1`, `udp`, `icmp` and `tcp.stream eq N` in your own capture.

## Resources

- [RFC 9293 — TCP](https://www.rfc-editor.org/rfc/rfc9293)
- [RFC 768 — UDP](https://www.rfc-editor.org/rfc/rfc768)
- [RFC 792 — ICMP](https://www.rfc-editor.org/rfc/rfc792)
- [IANA Port Registry](https://www.iana.org/assignments/service-names-port-numbers/service-names-port-numbers.xhtml)
