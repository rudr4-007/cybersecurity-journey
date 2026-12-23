# DNS, DHCP, NAT, VLANs and Routing Services

## 1. DNS

DNS maps names to records. A resolver obtains answers from authoritative DNS servers and caches responses where allowed.

Common record types:
- `A`: name to IPv4 address.
- `AAAA`: name to IPv6 address.
- `CNAME`: alias to another name.
- `MX`: mail exchangers.
- `NS`: authoritative name servers.
- `TXT`: text data, often used for verification and email policy.
- `SOA`: zone authority and serial/timing data.
- `PTR`: reverse lookup.
- `CAA`: which certificate authorities may issue certificates for a domain.

```bash
dig example.com
dig example.com A
dig example.com AAAA
dig example.com MX
dig +short example.com
nslookup example.com
```

DNS security topics include cache poisoning, DNSSEC, encrypted DNS transports (DoT/DoH), domain hijacking and defensive monitoring. DNSSEC provides origin authentication and data integrity for DNS data; it does not encrypt queries.

## 2. DHCP

DHCPv4 commonly follows DORA:
1. Discover — client seeks a DHCP server.
2. Offer — server offers configuration.
3. Request — client requests the offer.
4. Acknowledge — server confirms the lease.

A lease may include IP, subnet mask, default gateway, DNS servers and lease time. DHCP snooping and network segmentation can help defend against rogue DHCP servers on managed switches.

## 3. NAT and PAT

Network Address Translation changes address information as packets cross a router/firewall. PAT (port address translation) allows many private devices to share one public IPv4 address by tracking transport ports. NAT is not itself a firewall or a complete security control.

## 4. VLANs and segmentation

A VLAN separates Layer 2 broadcast domains. Network segmentation limits reachability between groups of devices. Use firewall/ACL policy to restrict communication to what is required. Misconfigured trunk ports, native VLANs and inter-VLAN routing can undermine segmentation.

## 5. Routing basics

A route specifies where traffic for a destination prefix should be sent. The default route (`0.0.0.0/0` for IPv4 or `::/0` for IPv6) is used when no more-specific route matches. Longer prefixes generally win (longest-prefix match).

## Resources

- [Cloudflare Learning Center — DNS](https://www.cloudflare.com/learning/dns/what-is-dns/)
- [RFC 1034 — DNS concepts](https://www.rfc-editor.org/rfc/rfc1034)
- [RFC 1035 — DNS specification](https://www.rfc-editor.org/rfc/rfc1035)
- [RFC 2131 — DHCP](https://www.rfc-editor.org/rfc/rfc2131)
- [RFC 3022 — Traditional NAT](https://www.rfc-editor.org/rfc/rfc3022)
