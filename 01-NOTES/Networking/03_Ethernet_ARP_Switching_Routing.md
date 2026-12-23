# Ethernet, MAC, ARP, Switching and Routing

## 1. MAC and Ethernet

A MAC address is a link-layer identifier used on a local network segment. Ethernet frames include source/destination MAC addresses, an EtherType/length field, payload and frame-check information. MAC addresses are not substitutes for IP addresses: IP is used for network-layer addressing and routing across networks.

## 2. ARP (IPv4)

Address Resolution Protocol maps an IPv4 address to a MAC address on the local link. A host checks its ARP cache; if the mapping is unknown, it may broadcast an ARP request and receive a reply. ARP is local-link scoped and can be abused through spoofing/poisoning on susceptible networks. Defences include switched-network controls, segmentation, monitoring and secure design.

```bash
ip neigh
arp -a       # if the legacy arp utility is installed
```

IPv6 uses Neighbor Discovery Protocol rather than ARP.

## 3. Switching

A Layer 2 switch learns source MAC addresses and the ports on which they appear, then forwards frames based on its MAC table. Unknown unicast and broadcast handling depends on frame/switch behaviour. VLANs create separate Layer 2 broadcast domains logically.

## 4. Routing

Routers forward IP packets between networks using routing tables. A routing decision generally uses longest-prefix match. A host sends traffic for destinations outside its local subnet to a default gateway.

```bash
ip route
ip route get 1.1.1.1
```

Dynamic routing protocols include OSPF and BGP; learn their purpose and security considerations after basic routing.

## 5. VLANs

A VLAN logically separates Layer 2 networks. 802.1Q tagging identifies VLAN membership on trunk links. VLANs are not a complete security boundary by themselves; routing, ACLs, firewall policy and correct switch configuration matter.

## Practice

Use your home router or an isolated lab. Inspect the default route and neighbour table. Draw a diagram with laptop, switch, router, gateway and remote server. Explain which MAC address is used on the first hop and why the destination IP remains the remote server's IP (subject to NAT/proxy behaviour).

## Resources

- [Cisco Networking Academy](https://www.netacad.com/)
- [RFC 826 — ARP](https://www.rfc-editor.org/rfc/rfc826)
- [RFC 8200 — IPv6](https://www.rfc-editor.org/rfc/rfc8200)
- [Cloudflare — Router](https://www.cloudflare.com/learning/network-layer/what-is-a-router/)
