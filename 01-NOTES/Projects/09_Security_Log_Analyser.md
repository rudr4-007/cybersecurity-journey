# Project: Security Log Analyser

## Purpose and inputs

Build a Python tool that parses sample authentication/application logs, validates timestamps and fields, normalises events, groups activity and reports noteworthy patterns. Use synthetic or public educational logs; do not publish real user data.

## Features

- Input format detection with explicit parser selection.
- Streaming line-by-line processing.
- Timestamp normalisation to UTC with source timezone preserved.
- Structured event schema: timestamp, host, user, source IP, action, result, event ID, raw-line hash and parse status.
- Counts by event type, user, host and time window.
- Candidate repeated-failure patterns with configurable thresholds.
- Optional enrichment using `ipaddress` for private/public/documentation classification.
- JSON/CSV/Markdown outputs and parser error report.

## Design

Keep parser adapters separate from event model and analysis. Use regex only for stable patterns; use JSON/CSV parsers for structured formats. Validate IP addresses with `ipaddress`. Avoid guessing missing fields. Include source filename and line number for traceability.

## Tests

Test malformed lines, multiline values, UTC offsets, daylight-saving transitions, duplicate events, large files, empty files, invalid IPs, embedded newlines and unexpected encodings. Test that secrets and personal data are redacted from sample output.

## Limitations

Threshold-based detection is not proof of maliciousness. Shared NAT addresses, service accounts, VPNs, automated jobs and log gaps can distort results. State assumptions and provide event samples for analyst validation.
