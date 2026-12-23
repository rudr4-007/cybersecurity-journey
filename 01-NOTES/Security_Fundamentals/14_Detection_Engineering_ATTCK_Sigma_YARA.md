# Detection Engineering, MITRE ATT&CK, Sigma and YARA

## Detection engineering lifecycle

A detection starts with a threat hypothesis and observable behaviour. Identify telemetry source, required fields, query, threshold/window, context enrichments, test method, false-positive conditions, severity, response and ownership. Deploy in monitor mode where appropriate; tune and document changes. Revalidate when logging schema, OS, application or attacker behaviour changes.

## IOCs versus TTPs

Indicators of Compromise include hashes, domains, IPs, filenames and other artefacts. They can be useful but are brittle and expire. Tactics, Techniques and Procedures describe behaviour and are often more durable. Use context, confidence, source reliability, first/last seen and expiration to avoid stale-block decisions.

## MITRE ATT&CK

ATT&CK Enterprise describes adversary tactics and techniques across platforms. ATT&CK for ICS and Mobile cover other domains. A mapping is a knowledge label, not proof of coverage. Record platform, technique, telemetry data source, detection analytic, test result and blind spots. Use D3FEND to explore defensive countermeasure knowledge.

## Sigma

Sigma is a generic rule format for describing log detections in a backend-neutral way. Rules specify title, id, status, description, log source, detection selections, condition, level, tags and false positives. Backend conversion changes field names/logic; validate the generated query against the actual event schema.

Conceptual rule structure:

```yaml
title: Example Suspicious Process Pattern
logsource:
  product: windows
  category: process_creation
detection:
  selection:
    Image|endswith: '\\example.exe'
  condition: selection
level: medium
```

This is illustrative. Do not deploy without confirming the field mapping and distinguishing legitimate software.

## YARA

YARA rules identify patterns in files or memory using text/hex strings and boolean conditions. Rules have metadata, strings and a condition. Use bounded patterns and test across representative benign/malicious corpora. Broad generic strings create false positives; overly specific hashes do not generalise. Treat YARA as classification support, not proof of maliciousness.

Illustrative structure:

```yara
rule Example_Sample_Marker {
  meta:
    description = "Training-only marker example"
  strings:
    $marker = "TRAINING_MARKER_123"
  condition:
    $marker
}
```

## Threat hunting

Threat hunting is hypothesis-driven investigation of telemetry that may not trigger an alert. Form a hypothesis, identify required data, query a defined time range, investigate outliers, correlate evidence, record conclusions and improve detections. A hunt that finds nothing still documents coverage and limitations.

## Behavioural baselines

Establish normal parent-child process relationships, account logon patterns, DNS, network connections, administrative tools and cloud API use. Baselines must adapt to changes and seasonal cycles. Do not confuse rare with malicious or common with safe.

## Testing detections

Use Atomic Red Team, vendor test events or safe local simulations. Define expected event, query result, alert, triage procedure and cleanup. Run tests in isolated systems and coordinate with SOC owners to prevent unnecessary incident escalation.
