# Wireshark and tcpdump — Packet Analysis

## 1. What packet analysis tells you

A packet capture records network frames visible to the capture interface. It helps troubleshoot DNS, TCP handshakes, TLS negotiation, retransmissions and application behaviour. It cannot automatically reveal encrypted HTTPS content; normally you see metadata and encrypted application data unless authorised decryption material is available.

## 2. Wireshark workflow

1. Select the correct interface.
2. Capture only traffic you are allowed to inspect.
3. Generate a known test action (e.g. visit a test website).
4. Stop capture and save privately if needed.
5. Use display filters to narrow results.
6. Select a packet and expand Ethernet/IP/TCP/UDP/application fields.
7. Use Follow TCP Stream carefully to understand a conversation.
8. Record the conclusion and timestamps.

Useful display filters:

```text
ip.addr == 192.168.1.10
ip.src == 192.168.1.10
tcp
udp
dns
http
tls
icmp
tcp.flags.syn == 1
```

A display filter changes what is shown, not what was captured. Capture filters are applied before/during capture and use a different syntax.

## 3. tcpdump basics

```bash
sudo tcpdump -D                       # list capture interfaces
sudo tcpdump -i <interface> -c 20     # capture 20 packets on a selected interface
sudo tcpdump -i <interface> 'port 53' # DNS port filter
sudo tcpdump -r sample.pcap           # read an existing capture
```

Use a specific interface and filter. Captures can contain sensitive information. Store them securely and do not commit them to a public repository.

## 4. What to look for

- DNS query/response pairs.
- TCP SYN, SYN-ACK and ACK.
- Retransmissions and duplicate ACKs.
- TCP resets.
- TLS ClientHello/ServerHello metadata.
- ICMP errors.
- Unexpected protocols or clear-text credentials in a controlled sample.

## 5. Important limitations

Encryption hides application content but not all metadata. Wi-Fi capture may not show all nearby traffic. Switches forward unicast traffic selectively. Time synchronisation affects correlation. A packet capture is evidence requiring context, not a complete explanation by itself.

## Resources

- [Wireshark User's Guide](https://www.wireshark.org/docs/wsug_html/)
- [Wireshark Display Filter Reference](https://www.wireshark.org/docs/dfref/)
- [tcpdump man page](https://www.tcpdump.org/manpages/tcpdump.1.html)
- [Wireshark sample captures](https://wiki.wireshark.org/SampleCaptures)
