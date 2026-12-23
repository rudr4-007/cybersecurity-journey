# SIEM and Security Analytics: Splunk SPL, Sentinel KQL, Wazuh and Elastic

## SIEM concept

A Security Information and Event Management platform ingests events, normalises fields, stores searchable data, correlates activity, generates alerts and supports investigation. A SIEM is only as useful as its source coverage, parsing, time quality, retention, access control and detection logic.

## Data pipeline

Sources -> agents/collectors -> transport -> parsing/normalisation -> enrichment -> storage/index -> analytics/rules -> alert/case -> investigation/response. Monitor dropped events, parser failures, source delays, clock skew, duplicate ingestion and cost growth.

## Splunk SPL fundamentals

SPL is a pipeline language. Example against a locally available training dataset:

```spl
index=windows EventCode=4625
| stats count as failures by user, src_ip
| sort - failures
```

Time series:

```spl
index=proxy status>=400
| timechart span=5m count by status
```

Learn `search`, `where`, `stats`, `timechart`, `eval`, `fields`, `table`, `rename`, `dedup`, `lookup`, `transaction` (use carefully), `rex`, `bin`, `join` limitations, macros, data models and accelerated searches. Field names depend on add-ons and data models; verify your source schema.

## Microsoft Sentinel and KQL

Kusto Query Language works over tables and records. Example:

```kusto
SecurityEvent
| where EventID == 4625
| summarize Failures=count() by Account, IpAddress
| order by Failures desc
```

Time series:

```kusto
SigninLogs
| where TimeGenerated > ago(24h)
| summarize Attempts=count() by bin(TimeGenerated, 1h), ResultType
```

Learn `where`, `project`, `extend`, `summarize`, `join`, `union`, `parse`, `extract`, `bin`, `ago`, `make-series` and watch join cardinality/cost. Table/column availability depends on connectors and licensing.

## Wazuh

Wazuh provides agents, manager, indexer/dashboard architecture, rules/decoders, vulnerability detection, file integrity monitoring and active response capabilities. Understand agent enrollment, secure communication, groups, configuration, log collection, rule levels, local rules, alert outputs and update lifecycle. Active response can change endpoints; test carefully and use approval/rollback.

## Elastic Security

Elastic uses ingest pipelines, ECS field conventions, Elasticsearch, Kibana and detection rules. Learn event schemas, KQL/ES|QL concepts, data views, timelines, cases, endpoint integration and retention. ECS consistency improves correlation across data sources.

## Detection and correlation

A rule should define behaviour, log source, fields, query, threshold/window, suppression, severity, ATT&CK mapping, false-positive conditions, triage steps and owner. Validate with safe test events. Avoid high-cost broad searches; filter early and monitor query resource use.

## SIEM security

Protect ingestion endpoints and API keys; restrict analyst/admin roles; encrypt data; audit searches/exports; control retention; separate production and test; and treat detections and dashboards as code with review/version history. SIEM access can expose sensitive employee, customer and incident data.
