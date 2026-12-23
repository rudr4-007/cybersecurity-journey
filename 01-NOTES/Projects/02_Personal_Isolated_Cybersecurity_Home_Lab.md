# Project: Personal Isolated Cybersecurity Home Lab

## Purpose

Create a controlled environment for operating-system, network, web, identity and defensive exercises without affecting college, home or public networks. The lab should be easy to reset and document.

## Logical architecture

```text
Host OS
  |-- Hypervisor / WSL2
       |-- Admin VM: Ubuntu
       |-- Security tools VM: Kali or Parrot
       |-- Windows client/server VM (licensed/evaluation terms permitting)
       |-- Vulnerable target: OWASP Juice Shop / WebGoat / DVWA
       |-- Monitoring VM: Wazuh / Zeek / Wireshark

Virtual switch: host-only / isolated internal network
No direct bridged path from vulnerable targets to public or college LAN
```

## Network modes

- Host-only: host and selected VMs communicate; no direct external network unless separately routed.
- Internal network: VMs communicate with each other; host may not be attached.
- NAT: guests can often reach the Internet through host translation; this is not necessarily isolation from other lab VMs.
- Bridged: VM appears directly on the physical LAN; avoid for vulnerable targets.

Use internal/host-only networking for vulnerable machines. If downloads are needed, update a clean VM through a controlled NAT window and disconnect it afterward.

## Lab inventory

Record VM name, OS/version, purpose, CPU/RAM/disk, virtual NIC mode, address, snapshot date, credentials location (never in a public repo), installed services and reset procedure. Store snapshots outside the Git repository if large.

## Safety controls

Disable shared clipboard/drag-drop for malware labs; avoid shared folders for vulnerable VMs; use synthetic accounts/data; snapshot before experiments; restrict outbound traffic; keep host OS patched; avoid storing personal credentials inside lab VMs; and destroy vulnerable cloud resources after use.

## Validation

Prove that vulnerable targets cannot reach the public network unexpectedly. Verify host firewall and hypervisor network configuration. Test DNS/route paths from each VM. Confirm monitoring captures only lab traffic. Keep a network diagram and change history.

## Deliverables

Architecture diagram, VM manifest, IP plan, isolation proof, baseline snapshots, setup notes, rules of engagement, data classification and reset procedure. Never publish passwords, keys or private network evidence.
