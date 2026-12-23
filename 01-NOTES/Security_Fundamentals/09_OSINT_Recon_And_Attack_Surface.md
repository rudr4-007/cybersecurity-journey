# OSINT, Reconnaissance, DNS Enumeration and Attack-Surface Management

## Passive and active reconnaissance

Passive reconnaissance uses information available without directly interacting with the target service (subject to source/platform terms). Active reconnaissance sends queries/probes to an asset and may be logged or disruptive. Passive does not automatically mean lawful: privacy, data protection and terms still apply. Active discovery requires explicit scope and authorisation.

## Information sources

Public DNS, RDAP/WHOIS, certificate transparency, organisation-published documents, code repositories, package registries, public cloud metadata exposure reports, search engines, vendor advisories and approved asset inventories can reveal technology and exposure. Validate source reliability, timestamp, ownership and context. Avoid collecting personal data unnecessarily.

## DNS and certificate inventory

For an owned domain, review registered records, authoritative name servers, MX/TXT/CAA, reverse DNS where applicable and certificate issuance history. Misconfigured subdomains, stale CNAMEs and dangling SaaS records can create takeover risk. Verify current DNS ownership and provider state before making changes.

## Subdomain and service inventory

Tools such as OWASP Amass, ProjectDiscovery Subfinder and httpx can support permitted asset inventory. Tool output is incomplete and may include stale or third-party-hosted systems. Build an authoritative asset list with owner, environment, criticality, DNS name, IP, service, exposure and evidence date.

## WHOIS/RDAP and Shodan

WHOIS/RDAP provide registration data subject to registry policy and privacy redaction. Shodan indexes exposed Internet services; results can be stale and banners do not prove vulnerability. Use platform data for exposure awareness and only validate assets you are authorised to test.

## theHarvester and Recon-ng

These tools aggregate information from public data sources/providers. API access, rate limits and provider availability vary. Review current module maintenance and source attribution. Do not assume a tool result is accurate or complete.

## Nmap concepts

Nmap can perform host discovery, TCP/UDP port scans, service/version detection and script-based checks. Learn state meanings: open, closed, filtered, open|filtered and unfiltered; results depend on probe, vantage point and firewall behaviour. Service/version detection is a fingerprint estimate. NSE scripts vary in safety and side effects. Use only owned/authorised targets.

Safe local example:

```bash
nmap -sV 127.0.0.1
```

For each scan, record scope, source, time, options, rate and output file. Do not infer that a closed port means there is no application exposure via another address/interface/path.

## Attack-surface management

An attack surface includes assets, identities, APIs, dependencies, cloud resources, third parties, human workflows, data stores and control planes. Maintain ownership and lifecycle state. Correlate external inventory with internal CMDB/cloud inventory, vulnerability scanners and business criticality. Asset discovery is a governance process as much as a scanning problem.

## Responsible use

Do not scan random ranges, enumerate third-party accounts, scrape personal profiles or attempt login/credential checks without permission. Search results and public exposure do not grant consent. Follow platform terms and applicable law.
