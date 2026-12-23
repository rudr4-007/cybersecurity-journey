# Threat Intelligence, CVE, NVD, CVSS and Responsible Disclosure

## Threat intelligence lifecycle

Requirements and direction define what decisions intelligence should support. Collection gathers technical and contextual data. Processing normalises, deduplicates and enriches. Analysis evaluates relevance, confidence and implications. Dissemination communicates findings to the right audience. Feedback improves requirements and quality.

## Strategic, operational and tactical intelligence

Strategic intelligence explains broad trends and business impact. Operational intelligence informs campaigns and planned defence. Tactical intelligence describes TTPs and behaviours. Technical intelligence includes IOCs such as hashes/domains/IPs. Different consumers need different detail and freshness.

## IOCs and context

For every indicator record type, value, source, first/last seen, confidence, context, TTL/expiry, false-positive risk and permitted sharing. IPs/domains can be reassigned or shared by legitimate services. Hashes identify exact files but do not generalise to variants. Do not block solely on low-confidence third-party feeds without impact analysis.

## MISP and OpenCTI

MISP supports structured sharing/management of threat indicators and events. OpenCTI models threat intelligence entities and relationships. Both require access control, source trust, data quality, maintenance and privacy review. Open-source software does not make every ingested feed accurate.

## CVE and NVD

CVE identifiers label publicly disclosed vulnerabilities. NVD enriches CVEs with data such as CVSS where available. A CVE entry can be incomplete, disputed or awaiting analysis. Match product, version, configuration and vendor advisory; do not rely solely on CPE matching or scanner severity.

## CVSS

CVSS provides a standardised technical severity score/vector. Base metrics represent intrinsic exploitability/impact characteristics; temporal/environmental metrics adjust context in CVSS versions. CVSS is not business risk. A critical score on an unreachable lab component may have lower immediate priority than a moderate issue on a sensitive exposed system.

## KEV and exploit intelligence

CISA Known Exploited Vulnerabilities catalogue identifies vulnerabilities known to be exploited in the wild. Exploit availability, public proof-of-concept, active exploitation, exposure and asset criticality influence priority. Verify dates, affected versions and mitigation status.

## Vulnerability disclosure

A disclosure policy defines in-scope assets, allowed testing, prohibited actions, data handling, safe harbour, reporting channel and timelines. Stop if you encounter sensitive data or out-of-scope systems. Provide concise reproducible evidence, impact, affected versions, remediation and contact information. Do not publish personal data, secrets or weaponised exploit details unnecessarily.

## CVE request and coordination

A CVE assignment is a coordination/identification process; it does not itself certify severity or exploitability. Work with a CNA/vendor, keep affected product/version details accurate, coordinate public timing and update records when new facts emerge.

## Bug bounty ethics

Programme scope and rules supersede generic tool availability. Avoid denial of service, social engineering, physical attacks, spam, data extraction and testing third-party providers unless specifically allowed. Use minimal proof and stop when impact is demonstrated. A valid report explains a security boundary failure, not just an interesting scanner output.
