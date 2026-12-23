# Ethernet, ARP, Switching, VLANs and Routing

## Ethernet and frames

Ethernet defines link-layer framing and addressing. A frame includes destination MAC, source MAC, EtherType/length, payload and frame check sequence. The FCS detects transmission errors; it is not cryptographic integrity. Switches learn source MAC addresses on ports and forward unicast frames using a MAC address table. Unknown unicast and broadcast traffic may be flooded within the VLAN.

A switch is a Layer-2 forwarding device; a router forwards between Layer-3 networks. Modern switches can perform Layer-3 routing as well. A collision domain and broadcast domain are different: switched full-duplex Ethernet eliminates classic shared-hub collisions, while VLANs divide broadcast domains.

## ARP

IPv4 Address Resolution Protocol maps a local IPv4 address to a MAC address. A host broadcasts an ARP request and the owner usually replies with an ARP response. Hosts cache mappings temporarily. Gratuitous ARP announces or probes an address. ARP has no native authentication, enabling spoofing/poisoning on an untrusted LAN. Defences include segmentation, switch protections such as Dynamic ARP Inspection where supported, DHCP snooping, static bindings for critical cases and encrypted higher-layer protocols.

IPv6 uses Neighbor Discovery (ICMPv6) rather than ARP; protections and monitoring must account for NDP and Router Advertisements.

## Switching and loop prevention

Switching tables map MAC addresses to ports. A switching loop can multiply broadcast frames and destabilise a LAN. Spanning Tree Protocol (STP) prevents loops by placing redundant links into a non-forwarding state; Rapid STP converges more quickly. Link aggregation combines links for bandwidth/resilience. Port security can limit learned MAC addresses but should not be treated as strong authentication.

## VLANs and trunking

A VLAN is a logical Layer-2 broadcast domain. Access ports usually carry one untagged VLAN; trunk ports carry multiple VLANs using IEEE 802.1Q tags. Native VLAN handling and allowed VLAN lists must be configured consistently. VLANs provide separation, but inter-VLAN routing, firewall policy and switch configuration determine whether zones can communicate. A VLAN alone is not a complete security boundary.

Common mistakes include allowing all VLANs on trunks, using inconsistent native VLANs, leaving unused ports active, placing management interfaces in user VLANs and permitting broad inter-VLAN access.

## Routing

Routers inspect the destination IP address and forward packets according to a routing table. Concepts:
- Connected route: directly attached network.
- Static route: manually configured path.
- Default route: used when no more-specific route matches.
- Dynamic routing: routers exchange reachability information.
- Longest-prefix match: most-specific matching prefix wins.
- Administrative distance/preference and metric: influence route selection within a vendor's routing model.

Interior Gateway Protocols include OSPF and IS-IS; BGP is used for inter-domain and some large internal routing. Understand the control plane (route learning/selection) and data plane (packet forwarding). Routing loops, route leaks, misadvertisements and weak route filtering can cause availability or security incidents.

## NAT and segmentation

NAT changes addresses and sometimes ports as packets pass through a device. PAT/NAPT allows many private hosts to share an external address by translating transport ports. NAT can obscure internal addressing but does not replace firewall policy, endpoint security or authentication. Segmentation uses VLANs, subnets, security groups, ACLs and firewalls to constrain communication between trust zones.

## Operational commands

```bash
ip link
ip addr
ip neigh
ip route
bridge link
bridge vlan show
```

On managed switches, use vendor commands to inspect MAC tables, trunk status, spanning tree and interface counters. Record configuration changes and maintain known-good backups.

## Defensive checklist

Disable unused ports; use 802.1X where appropriate; restrict trunk VLANs; protect management planes; use secure management protocols; monitor ARP/NDP anomalies; implement change control; separate user, server, guest, management and critical-device networks; and review inter-zone rules.
