# Packet Capture and Analysis with Wireshark, TShark and tcpdump

## Why packet analysis matters

A packet capture records network frames visible at a capture point. It can answer what communicated, when, using which protocol and with which observable metadata. It cannot necessarily show application plaintext because TLS encrypts payloads. Capture location, offload settings, clock accuracy, packet loss and network topology affect interpretation.

## Capture filters and display filters

A **capture filter** limits what is recorded; it uses libpcap syntax. A **display filter** hides or highlights packets after capture; it uses Wireshark's filter language. They are not interchangeable.

Examples of display filters:

```text
ip.addr == 192.0.2.10
tcp.port == 443
udp.port == 53
dns
http.request
icmp
(tcp.flags.syn == 1) && (tcp.flags.ack == 0)
tls.handshake.type == 1
```

Examples of capture filters (for an interface you administer):

```text
host 127.0.0.1
port 53
net 192.0.2.0/24
udp
```

## tcpdump examples

```bash
# List interfaces
sudo tcpdump -D

# Capture DNS on a permitted interface; stop with Ctrl-C
sudo tcpdump -i <interface> -nn 'port 53'

# Save a bounded lab capture
sudo tcpdump -i lo -nn -c 100 -w lab.pcap 'host 127.0.0.1'

# Read a saved file without capturing
 tcpdump -nn -r lab.pcap
```

Captures may contain passwords, session cookies, personal information or proprietary data. Store them securely, minimise collection, redact before sharing and delete when no longer needed. Check local law and authorisation before capturing.

## Wireshark workflow

1. Confirm scope, interface and time source.
2. Capture only the traffic needed.
3. Apply display filters and inspect endpoints/conversations.
4. Follow TCP streams where lawful and useful.
5. Reconstruct DNS, TCP, TLS and application flow.
6. Compare timestamps, retransmissions, resets and errors.
7. Note what is observed versus inferred; do not overclaim from a partial capture.
8. Preserve original capture hashes and analysis notes.

Useful Wireshark views include Protocol Hierarchy, Conversations, Endpoints, I/O Graphs, Expert Information and packet details. TShark is the command-line counterpart and can extract fields, apply filters and automate repeatable analysis.

## TCP analysis

Look for SYN/SYN-ACK/ACK, sequence/acknowledgement progression, retransmissions, duplicate ACKs, resets, window sizes, zero windows and FIN closure. A retransmission is evidence of a sender retry, not proof of a specific cause. Compare both directions and consider packet loss at the capture point.

## DNS analysis

Correlate query name/type, transaction ID, response code, answer section, TTL and timing. NXDOMAIN means the name does not exist according to that response; SERVFAIL means processing failed. Large, high-entropy, frequent or unusual DNS queries can merit investigation, but legitimate software can generate complex names.

## TLS analysis

Without keys, a capture still reveals handshake metadata such as version negotiation, SNI in many TLS 1.2/1.3 deployments unless encrypted client hello is used, certificates in visible handshake cases, timing, record sizes and connection behaviour. Do not assume packet inspection can read encrypted content. Key logging for owned test browsers/labs is sensitive and must not be used to decrypt third-party traffic.

## Evidence and reproducibility

Record capture interface, filter, start/end time, host clock, tool version, topology, file hash and any dropped-packet count. Keep an untouched original. Exported packet summaries should preserve enough context to reproduce the finding without leaking sensitive payloads.
