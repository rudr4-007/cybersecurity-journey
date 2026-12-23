# Python Data Analysis for Security: NumPy, pandas, Matplotlib and PCAP/Log Data

## Where data analysis fits

Security engineering uses data analysis to understand authentication patterns, firewall events, DNS activity, endpoint telemetry, vulnerability inventories, packet metadata and incident timelines. Data analysis does not replace knowledge of the source system. Always preserve schema, time zone, missing-value semantics and provenance.

## NumPy

NumPy provides efficient multidimensional arrays, vectorised operations, broadcasting and numerical routines. Arrays have a dtype; converting data may overflow or lose precision. Use `numpy` for numerical operations rather than Python loops when arrays are large and the operation is suitable for vectorisation.

## pandas

A `DataFrame` is a labelled two-dimensional table; a `Series` is a labelled one-dimensional vector. Read CSV/JSON/Parquet with explicit type/date handling. Inspect `.shape`, `.dtypes`, `.head()`, `.isna().sum()` and value counts before analysis. Use `.groupby()`, `.merge()`, `.pivot_table()` and time-series indexing to aggregate events.

```python
import pandas as pd

logs = pd.read_csv('auth-events.csv', parse_dates=['timestamp'])
logs['source_ip'] = logs['source_ip'].astype('string')
summary = (logs.groupby(['source_ip', 'event_type'])
               .size().rename('count').reset_index())
print(summary.sort_values('count', ascending=False).head(20))
```

Validate timestamps, duplicated IDs, missing values and unexpected categories. Avoid loading huge logs into memory; use chunking, a database or a columnar engine.

## Matplotlib

Use plots to expose patterns rather than decorate a report: time-series counts, histograms, distributions, scatter plots and heatmaps. Label axes, units, time zones, filters and data period. Do not let a graph hide small categories or imply causal relationships from correlation.

## Security analytics examples

- Authentication failure rate by source/user/time window.
- DNS query volume and high-entropy query candidates.
- Network flow volume by destination port or ASN.
- Endpoint process count by parent-child relationship.
- Vulnerability counts by severity, asset criticality and exposure.
- Alert volume before/after a detection change.

## Privacy and evidence

Minimise personal data, hash or pseudonymise identifiers where appropriate, restrict access, record query logic and preserve original source data. For incident response, keep derived data separate from original evidence and document transformations.

## Limits

A high count is not automatically malicious; a low count is not automatically benign. Time windows, collection gaps, NAT, proxying, shared accounts and sampling can distort conclusions. Correlate independent evidence and document assumptions.
