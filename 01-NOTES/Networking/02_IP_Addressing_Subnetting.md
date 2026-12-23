# IP Addressing, CIDR and Subnetting

## 1. IPv4 address

IPv4 is a 32-bit address written as four decimal octets, e.g. `192.0.2.10`. Each octet ranges from 0 to 255. An IP address is interpreted with a prefix length/subnet mask identifying the network portion.

Example: `192.168.10.25/24`

- `/24` means 24 network bits and 8 host bits.
- Mask: `255.255.255.0`.
- Network address: `192.168.10.0`.
- Broadcast address: `192.168.10.255`.
- Typical usable range: `.1` to `.254` for a conventional IPv4 subnet.

Special-purpose cases such as `/31` and `/32` have different rules; do not apply the usual usable-host formula blindly.

## 2. CIDR and subnet calculation

CIDR `/n` means n prefix bits. A conventional IPv4 subnet contains `2^(32-n)` addresses. If network and broadcast are reserved, the typical usable host count is `2^(32-n) - 2`.

| Prefix | Mask | Total addresses | Typical usable hosts |
|---:|---|---:|---:|
| /24 | 255.255.255.0 | 256 | 254 |
| /25 | 255.255.255.128 | 128 | 126 |
| /26 | 255.255.255.192 | 64 | 62 |
| /27 | 255.255.255.224 | 32 | 30 |
| /28 | 255.255.255.240 | 16 | 14 |
| /30 | 255.255.255.252 | 4 | 2 |

For `/26`, the block size in the last octet is 64: subnets start at 0, 64, 128 and 192. `192.168.1.70/26` belongs to network `192.168.1.64/26`; broadcast is `.127`; conventional usable addresses are `.65–.126`.

## 3. Private and special IPv4 ranges

Private RFC 1918 ranges:

- `10.0.0.0/8`
- `172.16.0.0/12`
- `192.168.0.0/16`

Other useful ranges: loopback `127.0.0.0/8`; link-local `169.254.0.0/16`; documentation ranges `192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24`.

## 4. IPv6 overview

IPv6 uses 128-bit addresses written in hexadecimal groups, e.g. `2001:db8::1`. `::` compresses consecutive zero groups once in an address. Know global unicast, link-local (`fe80::/10`), unique local (`fc00::/7`), loopback (`::1`), multicast (IPv6 has no broadcast), SLAAC and DHCPv6.

## 5. Subnetting practice method

1. Identify prefix length.
2. Determine host bits remaining.
3. Calculate block size in the relevant octet.
4. Find the network boundary at or below the address.
5. Calculate broadcast for conventional IPv4 subnets.
6. Identify usable range; verify with a calculator only after doing it manually.

## Resources

- [Cloudflare — IP address](https://www.cloudflare.com/learning/network-layer/what-is-an-ip-address/)
- [RFC 1918 — Private IPv4](https://www.rfc-editor.org/rfc/rfc1918)
- [RFC 4291 — IPv6 Addressing](https://www.rfc-editor.org/rfc/rfc4291)
- [Cisco Networking Academy](https://www.netacad.com/)
- [Subnetting practice](https://subnetipv4.com/)
