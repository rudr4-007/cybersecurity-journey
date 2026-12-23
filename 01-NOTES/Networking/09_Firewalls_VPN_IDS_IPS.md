# Network Security Controls: Firewalls, VPNs, IDS/IPS and Proxies

## Firewalls

A firewall enforces traffic policy between interfaces, hosts, networks, identities or workloads. Packet filters evaluate IPs, protocols and ports. Stateful firewalls track connection state. Application-aware firewalls inspect higher-layer context. Web Application Firewalls (WAFs) apply HTTP-specific rules; they do not replace secure application code.

A rule should describe source, destination, service, direction, identity/zone, purpose, owner, expiry and logging. Use default deny between trust zones, allow only required flows and remove stale rules. Order matters in many rule engines. Broad `any-any` rules create excess exposure. Test both intended and unintended paths after changes.

Host firewalls protect individual systems; network firewalls protect network boundaries. Cloud security groups and network ACLs provide cloud-specific filters and have different state/priority behaviour depending on provider.

## NAT versus firewall

NAT rewrites addresses or ports. A firewall permits or denies traffic based on policy and state. Many consumer routers implement both in the same appliance, which leads to the mistaken belief that NAT itself is a security control. An outbound NAT mapping may allow related return traffic, but explicit policy and host controls are still needed.

## IDS and IPS

An Intrusion Detection System observes activity and alerts; an Intrusion Prevention System can block or modify traffic inline. Signature-based detection matches known patterns; anomaly/behaviour-based methods compare against baselines or models. Network IDS sensors can be passive; inline IPS introduces availability and latency risks.

False positives are benign events flagged as suspicious; false negatives are malicious events not detected. Tune rules using validated traffic, asset context and change control. Keep signatures current, protect management interfaces, monitor sensor health and record packet loss.

Tools include Suricata, Snort and Zeek. Suricata/Snort are rule-driven IDS/IPS engines; Zeek produces structured protocol logs and supports network security monitoring. They are complementary, not identical.

## VPNs

A Virtual Private Network creates an authenticated encrypted tunnel across an untrusted or shared network. Site-to-site VPNs connect networks; remote-access VPNs connect individual devices/users. IPsec and TLS-based VPN designs differ. Strong identity, MFA, secure cryptographic settings, split/full tunnel policy, DNS behaviour, device posture and central logging are important.

A VPN shifts trust to the VPN endpoint and provider. It does not make an infected endpoint safe or anonymise all activity. Route leaks, split tunnelling, weak credentials and exposed management planes are common risks.

## Proxies and gateways

Forward proxies act for clients; reverse proxies act in front of servers. They can provide authentication, TLS termination, caching, content controls, load balancing and request logging. A proxy changes the path and can create trust issues around forwarded headers, client IP identity and TLS validation. Trust `X-Forwarded-For` only from known proxy hops.

## Zero trust and segmentation

Zero trust is an architectural approach: do not grant implicit trust based solely on network location; explicitly authenticate and authorise each resource access using identity, device, context and policy. Segmentation reduces blast radius but requires accurate asset inventory, service mapping and controlled inter-zone communication.

## Design and operations

Maintain a ruleset owner and rationale; use change review; log decisions without collecting excessive personal data; monitor dropped/allowed traffic at appropriate granularity; run configuration backups; test failover; and validate that emergency access does not become permanent broad access.
