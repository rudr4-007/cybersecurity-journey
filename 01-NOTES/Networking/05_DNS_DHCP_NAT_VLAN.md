# DNS, DHCP, NAT and Network Address Management

## DNS architecture

The Domain Name System is a distributed, hierarchical naming database. A stub resolver asks a recursive resolver; the recursive resolver uses cached records or queries the DNS hierarchy: root, TLD and authoritative name servers. A recursive resolver performs work on behalf of the client; an authoritative server publishes records for a zone.

Common records:

- `A`: hostname to IPv4 address.
- `AAAA`: hostname to IPv6 address.
- `CNAME`: alias to canonical name (not normally used at a zone apex in traditional DNS).
- `MX`: mail exchangers and priorities.
- `NS`: authoritative name servers.
- `SOA`: zone authority and serial/timing metadata.
- `TXT`: arbitrary text records used for verification and email policy.
- `PTR`: reverse lookup.
- `SRV`: service location.
- `CAA`: which certificate authorities may issue for a domain.

DNS uses UDP/53 for many queries and TCP/53 for zone transfers and cases requiring TCP. EDNS(0) expands DNS capabilities. TTL controls caching duration. Negative caching stores some failed lookup results.

## DNS security

Risks include cache poisoning, spoofed responses, rogue resolvers, unauthorised zone transfer, dangling records/subdomain takeover, DNS tunnelling, malicious domains and DNS rebinding. Defences include randomised source ports and transaction IDs, source validation, resolver controls, response rate limiting, restricted zone transfers, DNSSEC validation, logging, allowlists where suitable and secure registrar/account practices.

DNSSEC authenticates DNS data using digital signatures and a chain of trust; it does not encrypt DNS queries or hide browsing. DoH and DoT encrypt the channel to a resolver but shift trust to that resolver. They do not automatically make the answer trustworthy.

Commands:

```bash
dig example.com A
dig example.com AAAA
dig example.com MX
dig +trace example.com
dig -x 192.0.2.10
nslookup example.com
host -t NS example.com
```

Use domains you own or documentation domains for testing.

## DHCP

DHCPv4 uses UDP ports 67 (server) and 68 (client). DORA: Discover, Offer, Request, Acknowledge. Options can deliver subnet mask, router, DNS servers, lease time, NTP and other configuration. DHCP relay forwards requests across routed networks. Reservations map a client identifier/MAC to a known address but MAC addresses can be spoofed.

Security problems: rogue DHCP servers, starvation, malicious option injection and misconfigured relay. Network access control, switch DHCP snooping, trusted server ports, VLAN controls and monitoring reduce risk.

## NAT

- Static NAT: fixed mapping.
- Dynamic NAT: mapping from a pool.
- PAT/NAPT: many internal endpoints share an external IP using ports.
- DNAT/port forwarding: inbound destination translation.
- SNAT: source translation, often for outbound connections.

NAT changes packet headers and state. It can complicate IPsec, logging, geolocation, end-to-end connectivity and incident attribution. Record original and translated tuples where possible. NAT should not be used as a substitute for access controls.

## VLAN and addressing design

An IP subnet often maps to a VLAN, but the two are different concepts: VLAN is Layer 2; subnet is Layer 3. A network can have multiple subnets on a VLAN or multiple VLANs in an address plan depending on design. Use an IP address management (IPAM) inventory, document DHCP scopes, gateways, DNS and static reservations, and avoid overlap between on-premises and cloud address spaces.

## Operations

Inspect the local resolver configuration (`resolvectl status`, `/etc/resolv.conf`, Windows `Get-DnsClientServerAddress`), DHCP lease and routing state. Clear caches only when justified and record the prior state. A DNS failure can be name resolution, routing, firewall, authoritative data, resolver cache or DNSSEC validation—not simply “the Internet is down.”
