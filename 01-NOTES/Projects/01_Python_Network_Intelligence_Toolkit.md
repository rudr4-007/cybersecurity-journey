# Project: Python Network Intelligence Toolkit (Read-Only PCAP Analysis)

## Purpose

Build a tool that reads packet-capture files supplied by the operator and produces a concise report of protocols, DNS activity, endpoint pairs, address classes and timeline summaries. The tool is a parser/analytics utility, not an active scanner. Restrict data to captures from your own lab or an authorised engagement.

## Architecture

```text
PCAP/PCAPNG input
  -> file validation and size limits
  -> packet decoder (Scapy or PyShark/TShark backend)
  -> normalised event model
  -> aggregations (protocol, endpoint, DNS, flow, time)
  -> JSON + CSV + Markdown report
```

Separate file I/O, parsing, normalisation, statistics and rendering into modules. Keep raw packet content out of reports by default; packet captures can contain credentials, session data and personal information.

## Core features

- Validate file type, readability and maximum size.
- Display capture duration, packet count, timestamp range and link-layer type.
- Count protocols and common packet types.
- Summarise top source/destination IPs and TCP/UDP ports.
- Parse DNS query names, types, response codes and answer counts.
- Identify private, loopback, link-local, documentation, multicast and public address classes using Python `ipaddress`.
- Calculate per-minute packet/byte counts.
- Detect capture truncation, malformed packet parse failures and missing timestamps.
- Export JSON/CSV/Markdown with source file hash and tool version.

## Data model

A normalised event may contain timestamp (UTC), source/destination address, source/destination port, transport, application protocol guess, packet length, DNS question, response code and parse warnings. Use nullable fields rather than fabricated defaults. A protocol label is a best-effort dissection, not proof of application identity.

## Important implementation details

Use streaming packet iteration rather than loading all packets into memory. Bound input size and report size. Handle invalid packet layers. Avoid storing payloads unless a specific analysis requires them and the engagement permits it. Redact sensitive names/IPs before sharing. Make DNS parsing resilient to compression and malformed records by relying on a maintained decoder.

## Validation

Use public sample captures intended for education or generate simple traffic between local lab VMs. Compare protocol counts with Wireshark/TShark. Test empty captures, malformed frames, truncated input, IPv6, fragmented traffic, duplicate packets, large captures and mixed time zones. Confirm that output is deterministic for a fixed file.

## Acceptance criteria

- No packet is transmitted by the tool.
- Input limits and parser errors are handled safely.
- A report can be reproduced from the same input.
- Reports state assumptions and limitations.
- Sensitive payloads are not included by default.

## Documentation

Include supported formats, dependencies, install/run commands, sample output, data-handling warning, test suite, limitations and screenshots from synthetic lab data.
