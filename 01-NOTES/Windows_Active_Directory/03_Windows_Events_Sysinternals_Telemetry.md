# Windows Event Logs, Sysmon, ETW and Sysinternals

## Event logs

Windows Event Log stores structured events in channels such as System, Application, Security, Setup and provider-specific Operational logs. Each event may include provider, Event ID, level, timestamp, computer, record ID and event data. Event IDs are meaningful only in provider/context; do not interpret an ID in isolation.

Useful channels:
- Security: logon, account management, policy and object-access events depending on audit policy.
- System: service, driver, boot and OS component events.
- PowerShell Operational: script/module logging when enabled.
- Sysmon Operational: endpoint telemetry from configured Sysmon rules.
- Defender and firewall channels: security-product activity.

PowerShell:

```powershell
Get-WinEvent -LogName Security -MaxEvents 20
Get-WinEvent -FilterHashtable @{LogName='System'; Level=2; StartTime=(Get-Date).AddHours(-4)}
wevtutil el
```

Access to Security events commonly requires elevated permissions. Log retention and audit configuration determine what evidence exists.

## Important audit concepts

Windows audit policy can record logon/logoff, account logon, account management, process creation, object access, policy changes, privilege use and system events. Enabling every category without sizing storage creates noise. Define use cases, tune policy, test event generation and forward logs reliably.

Process creation auditing (such as Security 4688 when configured) can capture command lines in some configurations. PowerShell script block/module logging provides additional evidence but must be balanced with privacy and storage. Protected Event Logging can help protect sensitive logged content in supported environments.

## Sysmon

Sysmon is a Sysinternals system service and driver that records detailed system activity to its Operational event channel. Event families include process creation, network connections, file creation, registry changes, image loading, DNS queries and other telemetry depending on version/configuration. Sysmon does not analyse every event as malicious; it supplies telemetry for SIEM/detection.

Use a reviewed configuration, document included/excluded events, size the log, monitor service health and retest after OS or Sysmon updates. Rule tuning is environment-specific; community configurations are starting points, not drop-in guarantees.

## Sysinternals utilities

- Process Explorer: process tree, handles, DLLs, signatures and resource usage.
- Autoruns: configured auto-start locations.
- TCPView: listening/connected sockets and process attribution.
- Process Monitor: file, Registry, process/thread events.
- Sigcheck: file signatures, versions and hashes.
- PsExec: remote process execution for authorised administration; highly privileged and sensitive.
- RAMMap: memory usage analysis.

Verify publisher/signature and download only from Microsoft's official Sysinternals distribution. Some tools can be abused by attackers; monitor use and restrict administration.

## ETW and telemetry

Event Tracing for Windows is a high-performance tracing facility used by OS and applications. Providers emit events; sessions collect them; consumers analyse them. ETW can provide detailed process, network and system activity but requires thoughtful collection and filtering.

## Correlation

Correlate user logon, process creation, parent process, image hash/signature, command line, network connection, DNS lookup, file creation and registry/service changes. Use process GUIDs or unique process identifiers when available; PID alone is reused. Ensure endpoint and SIEM clocks are synchronised.

## Defensive monitoring

Alert on unusual admin creation, disabled security tooling, unexpected service installation, abnormal PowerShell activity, rare remote administration paths, suspicious parent-child processes and unsigned binaries in sensitive locations. Validate detections against legitimate admin tools and software deployment patterns.
