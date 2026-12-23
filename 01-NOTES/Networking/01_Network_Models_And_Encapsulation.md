# Network Models, Topologies and Encapsulation

## 1. What a network is

A computer network is a set of endpoints and forwarding systems that exchange data over wired, wireless, or virtual links using agreed protocols. A protocol defines message formats, ordering, state, error handling and meanings. Networks are classified by reach and ownership: PAN, LAN, WLAN, campus network, MAN, WAN, data-centre fabric, overlay and the Internet. Topologies include point-to-point, star, tree, ring, mesh, spine-leaf and hub-and-spoke.

A packet's path may cross a host network stack, access switch, router, firewall, load balancer, ISP, CDN and destination network. Each intermediary has a role and policy. Do not assume that two machines with private addresses can communicate without routing, NAT or a tunnel.

## 2. OSI model

| Layer | Name | Main responsibility | Examples |
|---:|---|---|---|
| 7 | Application | Application-level messages and semantics | HTTP, DNS, SMTP, SSH |
| 6 | Presentation | Representation, encoding, compression, cryptographic presentation | UTF-8, ASN.1, TLS concepts |
| 5 | Session | Dialog and session coordination | RPC/session concepts |
| 4 | Transport | Process-to-process delivery, ports, reliability or datagrams | TCP, UDP |
| 3 | Network | Logical addressing and forwarding between networks | IPv4, IPv6, ICMP, routing |
| 2 | Data Link | Local-link framing and MAC addressing | Ethernet, 802.11, VLAN tags |
| 1 | Physical | Signalling and medium | Copper, fibre, radio |

The model is a teaching and troubleshooting framework, not a strict implementation blueprint. TCP/IP is commonly described with link, Internet, transport and application layers. Map layers approximately: OSI 1-2 to link; 3 to Internet; 4 to transport; 5-7 to application.

## 3. Encapsulation

When an application sends data, each layer adds metadata. A simplified HTTP-over-TCP-over-IP-over-Ethernet path is:

```text
Application data (HTTP)
  -> TCP segment (source/destination ports, sequence numbers)
     -> IP packet (source/destination IP, TTL or Hop Limit)
        -> Ethernet frame (source/destination MAC, EtherType, FCS)
           -> bits/signals on the medium
```

At the receiving host, each layer validates and removes its own header, then passes the payload upward. A router normally removes the incoming link-layer frame and builds a new one for the next hop; it forwards the IP packet rather than preserving the original Ethernet frame end-to-end. NAT may rewrite addressing and transport checksums.

## 4. Addresses and identifiers

- **MAC address:** link-layer identifier used on a local segment; it is not a global identity and can be changed or spoofed.
- **IP address:** logical network-layer locator; routing decisions use prefixes.
- **Port:** transport-layer number identifying an application endpoint on a host.
- **DNS name:** human-readable name resolved to records; it is not itself an IP address.
- **Socket endpoint:** protocol plus local/remote IP and port, often represented as a 5-tuple: protocol, source IP, source port, destination IP, destination port.

## 5. MTU, fragmentation and path MTU

MTU is the maximum payload a link-layer interface can carry in one frame. Ethernet commonly uses a 1500-byte IP MTU; jumbo frames are deployment-specific. IPv4 can fragment packets, while IPv6 routers do not fragment forwarded packets; the source may use a Fragment extension header. Path MTU Discovery helps senders avoid oversize packets. ICMP filtering that blocks required messages can cause black-hole failures.

## 6. Common concepts

- **Unicast:** one sender to one receiver.
- **Broadcast:** one sender to all hosts on a broadcast domain; IPv4 uses limited and directed broadcast concepts, while IPv6 has no broadcast.
- **Multicast:** one-to-many group delivery.
- **Anycast:** same address advertised from multiple locations; routing chooses a path, often the nearest by routing metric.
- **Latency:** time delay; **jitter:** variation in delay; **throughput:** achieved transfer rate; **goodput:** useful application payload rate.

## 7. Troubleshooting by layer

Start with physical link and Wi-Fi association; inspect local IP, prefix and gateway; test local routing; resolve DNS; establish transport connectivity; then inspect TLS and application responses. A successful ping does not prove that an application works, and failed ping does not prove that TCP service is unavailable because ICMP may be filtered.

## 8. Security implications

Layer boundaries are trust boundaries. MAC filtering is weak identity control; IP allowlists can be bypassed if identity is not authenticated; DNS can be manipulated; ports can expose unintended services; routing and VLAN mistakes can join trust zones; malformed packets can stress parsers. Use layered controls: strong authentication, segmentation, least privilege, patching, encryption, telemetry and robust parsing.
