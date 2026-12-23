# Blue Team, SOC, SIEM and Detection Engineering

## 1. SOC workflow

A Security Operations Centre monitors/investigates security events. Typical workflow: telemetry collection → normalisation → detection/correlation → alert triage → investigation → escalation/response → closure and lessons learned.

A SIEM aggregates logs/events, supports correlation/search, dashboards and alerting. EDR focuses on endpoint activity/response. XDR correlates signals across multiple security domains.

## 2. Log sources

Windows Security/System/Application event logs; Sysmon; Linux authentication/system/service logs; firewall/VPN/DNS/proxy/web logs; cloud audit logs; endpoint/network telemetry.

Understand timestamp/timezone, host, user, event ID, process, source/destination, severity and outcome. Normalise time before correlating systems.

## 3. SIEM tools

- Splunk: search, dashboards, correlation and alerts.
- Microsoft Sentinel: cloud SIEM; KQL is its query language.
- Wazuh: open-source security monitoring/XDR capabilities.
- Elastic Security: search and detection across Elastic data.

Learn one platform deeply; concepts transfer.

## 4. Detection engineering

A useful detection defines threat behaviour, data source, query/rule, expected false positives, severity, triage instructions and response actions. Tune detections as environments change. An alert is not proof of compromise.

- Sigma: generic rule format for describing log detections.
- YARA: pattern-matching rules for files/memory, often used in malware research.
- MITRE ATT&CK mapping: behaviour categories; mapping should be evidence-based.

## 5. Threat hunting

Threat hunting is a hypothesis-driven search for suspicious activity that may not have triggered alerts. State a hypothesis, define data sources, query, validate leads, document findings and turn useful discoveries into detections.

## 6. Home SOC project

Use a Windows test VM with Sysmon and a Linux VM with Wazuh or another lab SIEM. Generate benign test events (logins, process starts, file changes), collect logs, create a simple detection and document triage. Never ingest sensitive personal/institutional logs into a public service.

## Resources

- [Wazuh documentation](https://documentation.wazuh.com/)
- [Splunk free training](https://www.splunk.com/en_us/training/free-courses/overview.html)
- [Microsoft Learn — Sentinel](https://learn.microsoft.com/en-us/azure/sentinel/)
- [KQL documentation](https://learn.microsoft.com/en-us/kusto/query/)
- [Sysmon documentation](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon)
- [Sigma rules](https://sigmahq.io/)
- [YARA documentation](https://yara.readthedocs.io/)
- [MITRE ATT&CK](https://attack.mitre.org/)
