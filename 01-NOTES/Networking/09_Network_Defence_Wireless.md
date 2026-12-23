# Network Defence, Firewalls, IDS/IPS, VPNs and Wireless

## 1. Firewalls

A firewall enforces traffic policy between interfaces, networks or hosts. Rules may consider source/destination addresses, ports, protocol, connection state and application identity. Apply least privilege: allow required traffic and deny unnecessary traffic. Rule order and default policy matter.

- Stateless filtering: evaluates packets against rules individually.
- Stateful filtering: tracks connection state.
- Application-aware controls: inspect higher-layer context.
- Network ACLs and host firewalls protect different boundaries.

## 2. IDS and IPS

- IDS: monitors and alerts on suspicious activity.
- IPS: can block/alter traffic inline.
- Signature detection matches known patterns.
- Anomaly/behaviour detection identifies deviations from baselines.
- False positives and false negatives must be measured and tuned.

Examples: Suricata and Snort. Zeek is a network security monitoring framework that produces structured metadata/logs.

## 3. VPNs and proxies

A VPN creates an encrypted tunnel between endpoints or networks; it changes network paths and trust boundaries but does not make a device inherently secure. A proxy forwards application requests and may enforce policy, cache content or inspect traffic. Understand split tunnelling, DNS behaviour, certificate trust and endpoint security.

## 4. Wireless fundamentals

Wi-Fi is based on IEEE 802.11. Important concepts include SSID, access point, station, channels, 2.4/5/6 GHz bands, association, roaming and management frames.

- WPA2 commonly uses AES-CCMP in modern configurations.
- WPA3 improves authentication protections and includes SAE for personal networks.
- WPS can weaken deployment security if poorly configured.
- Rogue access points and evil-twin scenarios are risks; enterprise controls include 802.1X/EAP, certificate validation and monitoring.

Do not capture, deauthenticate or crack networks you do not own or have written permission to test. Learn using your own router/lab and official docs.

## 5. Segmentation and zero trust

Segmentation limits lateral movement by separating workloads and controlling traffic. Zero trust continually evaluates identity, device posture and context rather than assuming internal network location equals trust.

## Resources

- [Suricata documentation](https://docs.suricata.io/)
- [Snort documentation](https://docs.snort.org/)
- [Zeek documentation](https://docs.zeek.org/)
- [WireGuard documentation](https://www.wireguard.com/quickstart/)
- [Wi-Fi Alliance security](https://www.wi-fi.org/discover-wi-fi/security)
- [NIST Zero Trust Architecture SP 800-207](https://csrc.nist.gov/pubs/sp/800/207/final)
