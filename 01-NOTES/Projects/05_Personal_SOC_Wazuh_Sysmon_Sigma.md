# Project: Build a Personal SOC with Wazuh, Sysmon and Sigma

## Purpose

Build a defensive monitoring environment that collects endpoint/network events, normalises them, detects selected behaviours and produces reproducible incident reports. Use synthetic activity and owned VMs.

## Architecture

```text
Windows endpoint -- Sysmon + Windows Event Log --\
Linux endpoint ---- journald/audit/log files -------> Wazuh manager/indexer/dashboard
Network sensor ---- Zeek/Suricata logs ------------/        |
                                                        alerts/cases
                                                          |
                                              investigation and report
```

## Data sources

Start with Windows Security/System, PowerShell, Sysmon, Linux authentication/system logs and local network telemetry. Document audit policy, Sysmon configuration version, event schema, timestamp/timezone and retention. Monitor whether data stops arriving.

## Wazuh concepts

Understand agent registration, enrollment/authentication, groups, configuration, manager rules/decoders, indexer, dashboard, vulnerability detection, file integrity monitoring and active response. Restrict agent/manager ports to the lab network, protect certificates/keys, patch components and back up configuration.

## Detection content

Create a small, documented set of detections:
- repeated failed logons from one host/account;
- new local administrator membership;
- unexpected service or scheduled-task creation;
- changes to critical files;
- unusual PowerShell script block activity;
- rare process parent-child relationship;
- unexpected remote management connection.

For every rule document log source, fields, logic, threshold, severity, ATT&CK mapping, false positives, test event, expected alert and triage steps. Use Sigma as a portable description when useful; conversion to SIEM query must be validated.

## Investigation workflow

Confirm alert time and asset; identify user/process/IP; pivot to endpoint, identity, DNS and network events; compare baseline; identify related events; determine scope; preserve evidence; record confidence; and recommend containment/fix. Use `process GUID`/unique event identifiers where available rather than PID alone.

## Validation

Generate benign test events in the lab; verify source telemetry and alert; test expected false positives; test missing logs; simulate time skew; restart agents; and verify service health. Avoid destructive malware or credential dumping. Use Atomic Red Team test cases only after reviewing prerequisites and impact.

## Deliverables

Architecture, install/configuration notes, data source matrix, detection-as-code repository, test evidence, dashboards, incident report samples, limitations and resource/capacity notes.
