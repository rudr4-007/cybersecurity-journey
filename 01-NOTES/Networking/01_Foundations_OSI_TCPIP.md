# Networking Foundations — OSI and TCP/IP

## 1. What a network is

A computer network is a set of connected devices that exchange data using agreed protocols. A protocol defines message format, meaning, sequencing and expected behaviour. Networking covers addressing, forwarding, reliability, performance and security.

## 2. OSI model

| Layer | Name | Examples / responsibilities |
|---:|---|---|
| 7 | Application | HTTP, DNS, SMTP; services used by applications |
| 6 | Presentation | Data representation, encoding and encryption concepts |
| 5 | Session | Dialog/session management concepts |
| 4 | Transport | TCP, UDP, ports, reliability, flow control |
| 3 | Network | IP addressing and routing |
| 2 | Data Link | Ethernet, Wi-Fi MAC addressing, frames and switching |
| 1 | Physical | Radio, copper, fibre and signalling |

The OSI model is a teaching/troubleshooting model. Real protocols do not always fit perfectly into one layer.

## 3. TCP/IP model

A common four-layer view:

- Application: HTTP, DNS, SSH, SMTP.
- Transport: TCP, UDP.
- Internet: IPv4/IPv6, ICMP.
- Link: Ethernet, Wi-Fi and physical access.

Some textbooks use five layers by separating physical from link.

## 4. Encapsulation

As data travels down the stack, each layer adds a header (and sometimes trailer): application data → transport segment/datagram → IP packet → link-layer frame → bits/signals. The receiver processes the layers in reverse. This is why a packet capture can display Ethernet, IP, TCP and HTTP/TLS details for one communication.

## 5. Network types and topology

- LAN: local area network.
- WAN: wide area network.
- MAN: metropolitan area network.
- PAN: personal area network.
- Client/server: clients request services from servers.
- Peer-to-peer: peers communicate directly for a task.
- Star, mesh, bus and hybrid describe common network topologies.

## 6. Troubleshooting order

1. Check physical/link state and Wi-Fi association.
2. Check local interface address and subnet.
3. Check default gateway and route.
4. Check DNS resolution.
5. Check destination service/port.
6. Check proxy, firewall, VPN and application configuration.

Use `ip addr`, `ip route`, `ping`, `dig`, `curl -v` and `ss` on your own machine. A failed ping alone does not identify the cause.

## Resources

- [Cisco Networking Academy](https://www.netacad.com/)
- [Cloudflare Learning Center](https://www.cloudflare.com/learning/)
- [RFC Editor](https://www.rfc-editor.org/)
- [Wireshark Wiki](https://wiki.wireshark.org/)
