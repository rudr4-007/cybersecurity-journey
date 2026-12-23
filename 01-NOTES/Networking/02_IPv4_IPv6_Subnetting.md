# IPv4, IPv6, CIDR and Subnetting

## 1. IPv4 representation

IPv4 is a 32-bit address written as four decimal octets, each 0-255, such as `192.0.2.10`. An address consists of a network prefix and host portion. CIDR notation `/24` means the first 24 bits are the prefix; the corresponding mask is `255.255.255.0`.

### Key ranges

- Private IPv4: `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`.
- Loopback: `127.0.0.0/8`; localhost is commonly `127.0.0.1`.
- Link-local: `169.254.0.0/16`.
- Documentation examples: `192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24`.
- Unspecified: `0.0.0.0`; limited broadcast: `255.255.255.255`.
- Multicast: `224.0.0.0/4`.

Private addresses are not routed globally by default. NAT is commonly used for Internet access, but NAT is not a security boundary by itself.

## 2. Subnet arithmetic

For a prefix `/p`, host bits = `32 - p`. The number of addresses is `2^(32-p)`. Traditional IPv4 subnetting reserves network and broadcast addresses in ordinary subnets, so usable host addresses are often total minus two. Exceptions include `/31` point-to-point links and `/32` single-host routes.

Example: `192.168.10.0/26` has 6 host bits, 64 total addresses and usually 62 usable host addresses. The block size in the last octet is 64. Subnet boundaries are `.0`, `.64`, `.128`, `.192`. The `.64/26` subnet spans `.64` through `.127`; its broadcast is `.127` and common host range `.65`-`.126`.

### Fast binary method

Convert each octet to 8 bits. A subnet mask has contiguous 1 bits followed by 0 bits. Network address = IP bitwise AND mask. Host part = IP bitwise AND inverse mask. Broadcast = network address with all host bits set to 1. Block size in an octet is `256 - mask_octet` where the prefix boundary falls.

### Worked example

Address: `10.20.30.77/27`. A `/27` leaves 5 host bits, so each block is 32 addresses. In the last octet, blocks begin 0, 32, 64, 96, etc. Address 77 is in the 64-95 block. Network `10.20.30.64`, broadcast `10.20.30.95`, usable traditional host range `.65`-`.94`.

## 3. Subnet design

Subnets separate broadcast domains and help apply access policies. Allocate by required host count, growth, zone, service role and routing summarisation. Avoid overlapping address plans, document gateway/DHCP/DNS settings, reserve infrastructure ranges and use summarised prefixes where possible. VLSM allocates different prefix sizes to different segments.

## 4. IPv6

IPv6 addresses are 128 bits written as eight hexadecimal groups, e.g. `2001:db8:1234:1::10`. Leading zeros in a group can be omitted; one run of zero groups can be compressed once with `::`. `/64` is common for LAN subnets, though allocation depends on network design. `2001:db8::/32` is for documentation.

Important IPv6 address types:
- Global unicast: globally routable space, commonly within `2000::/3`.
- Link-local: `fe80::/10`; used on a local link and not routed.
- Unique local: `fc00::/7` (commonly locally assigned from `fd00::/8`).
- Multicast: `ff00::/8`.
- Loopback: `::1`; unspecified: `::`.

IPv6 replaces ARP with Neighbor Discovery Protocol (NDP), uses ICMPv6 for essential control functions and has no broadcast. SLAAC and DHCPv6 can both participate in address configuration. Router Advertisements communicate prefixes and default-router information. Rogue RAs, NDP spoofing and insecure transition mechanisms are security concerns.

## 5. Default gateways and routing

A host compares a destination address with its local prefix. If the destination is local, it resolves the local link-layer address; otherwise it forwards to the default gateway. A routing table contains destination prefixes, next hops, interfaces and metrics. Longest-prefix match selects the most specific route.

Commands:

```bash
ip addr show
ip route show
ip -6 route show
ip neigh show
```

Windows equivalents include `ipconfig /all`, `route print` and `Get-NetRoute`.

## 6. DHCP and address conflicts

DHCP commonly uses Discover, Offer, Request, Acknowledge (DORA). A client may temporarily self-assign a link-local address if DHCP fails. Duplicate IPs cause intermittent connectivity; inspect DHCP leases, ARP/NDP tables and address-management records. Static addresses must be excluded from dynamic pools.

## 7. Security

Use ingress/egress filtering, anti-spoofing controls, segmentation, IPv6-aware firewall policies, secure router advertisements, managed DHCP, address management, logging and periodic review. Do not assume disabling IPv6 makes a host secure; unmonitored IPv6 can create a parallel path that bypasses intended IPv4 controls.
