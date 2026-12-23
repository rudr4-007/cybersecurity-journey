# Network Troubleshooting, Performance and Baselines

## A structured diagnostic model

1. Define the symptom, affected users, assets, time window and recent changes.
2. Check physical link, Wi-Fi association, power and interface state.
3. Inspect address, prefix, gateway, DNS resolver and route table.
4. Test local gateway reachability, then a known IP, then DNS resolution.
5. Test transport to the required port; ICMP success is not proof of service availability.
6. Inspect TLS certificate/handshake and application status.
7. Compare client/server/proxy/firewall logs and packet captures.
8. Record evidence, root cause, mitigation, residual risk and verification.

## Commands

Linux:

```bash
ip addr
ip route
ip neigh
ping -c 4 127.0.0.1
tracepath example.com
traceroute example.com
resolvectl status
dig example.com
curl -vI https://example.com
ss -s
```

Windows PowerShell:

```powershell
Get-NetIPConfiguration
Get-NetRoute
Get-DnsClientServerAddress
Test-NetConnection example.com -Port 443
Resolve-DnsName example.com
tracert example.com
pathping example.com
netstat -ano
```

## Performance concepts

Bandwidth is theoretical/available capacity; throughput is achieved transfer rate; goodput is useful application data; latency is delay; jitter is latency variation; loss is missing packets. Queueing, congestion, wireless interference, duplex mismatch, MTU mismatch, CPU load, DNS latency and overloaded servers all affect application performance.

Use baselines for normal traffic volume, protocol mix, destination patterns, connection rates, DNS query types, error rates, latency and packet loss. Baselines must account for business cycles and maintenance windows. An anomaly is a prompt for investigation, not proof of compromise.

## DNS versus connectivity

If `curl https://1.1.1.1` works but `curl https://example.com` fails, DNS may be involved, but certificate hostname checks and proxy behaviour complicate simplistic tests. Compare resolver settings, query responses, authoritative records, cache and DNSSEC. Do not permanently hard-code public DNS as a universal fix.

## Time and observability

Synchronised time helps correlate logs and packet captures. Monitor NTP offset, log ingestion delay, dropped packets and sensor uptime. Keep clocks in UTC or record timezone precisely. Correlation requires source identity, event IDs, time, network tuple and relevant process/user context.

## Documentation

A useful network record includes topology, IPAM, VLANs, routing, firewall policy, DNS/DHCP dependencies, device ownership, version, change date and failure procedure. Keep diagrams current and do not publish internal addressing or sensitive topology outside the intended audience.
