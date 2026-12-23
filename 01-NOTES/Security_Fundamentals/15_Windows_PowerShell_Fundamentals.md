# Windows and PowerShell Fundamentals for Cybersecurity

## 1. Why Windows matters

Windows endpoints and Windows Server are common in businesses. Blue teams investigate Windows event logs and endpoint telemetry; penetration testers assess Windows configuration and Active Directory in authorised labs. Learn administration before learning attack techniques.

## 2. Windows concepts to understand

- **Kernel and user mode:** privileged operating-system code runs in kernel mode; ordinary applications run in user mode and request services through system calls/APIs.
- **Processes and threads:** a process owns resources and an address space; threads execute within a process.
- **Services:** background programs managed by the Service Control Manager.
- **Registry:** hierarchical configuration database. Know hives such as `HKEY_LOCAL_MACHINE` and `HKEY_CURRENT_USER`; do not edit blindly.
- **NTFS:** filesystem with access-control lists (ACLs), ownership, inheritance and auditing.
- **UAC:** User Account Control helps prevent unintended administrative changes; it is not a substitute for least privilege.
- **Event logs:** structured records used for troubleshooting and security investigations.
- **Defender Firewall and Microsoft Defender:** host firewall and endpoint protection capabilities.
- **Local accounts vs domain accounts:** local identities exist on one device; domain identities are managed centrally through directory services.

## 3. Command Prompt essentials

Run these on your own Windows machine. Most commands below inspect state rather than change it.

```cmd
whoami
whoami /groups
hostname
systeminfo
ipconfig /all
route print
arp -a
netstat -ano
tasklist
sc query
wevtutil el
```

What they show:

- `whoami`: current identity; `/groups` shows group memberships.
- `systeminfo`: operating-system and hardware summary.
- `ipconfig /all`: interfaces, addresses, DNS and DHCP configuration.
- `route print`: local routing table.
- `arp -a`: cached IPv4-to-MAC mappings.
- `netstat -ano`: network endpoints, listening ports and process IDs.
- `tasklist`: running processes.
- `sc query`: service status.
- `wevtutil el`: event-log names.

Use `command /?` for built-in help. Do not terminate processes, change services or edit the registry until you know the effect and have a recovery plan.

## 4. PowerShell fundamentals

PowerShell is a shell and scripting language. Unlike traditional text-only pipelines, PowerShell commonly passes .NET objects between commands. A command is often called a **cmdlet** and follows `Verb-Noun` naming.

```powershell
Get-Help Get-Process -Examples
Get-Command *Service*
Get-ComputerInfo
Get-Date
Get-Location
Get-ChildItem
Get-Process | Sort-Object CPU -Descending | Select-Object -First 10
Get-Service | Where-Object Status -eq 'Running'
Get-NetIPConfiguration
Get-NetTCPConnection
```

Important pipeline concepts:

- `Get-Command`: discover commands.
- `Get-Help`: read syntax and examples; update help only using approved procedures.
- `Where-Object`: filter objects.
- `Select-Object`: choose properties.
- `Sort-Object`: sort objects.
- `Format-Table` / `Format-List`: format for display; avoid formatting before further data processing.
- `Export-Csv`: export structured results for analysis.

### Variables, arrays, and conditions

```powershell
$name = 'student'
$ports = @(22, 53, 80, 443)
foreach ($port in $ports) {
    "Review service using port $port"
}

if ($ports -contains 443) {
    'HTTPS is in the study list'
}
```

### Functions and error handling

```powershell
function Get-LabGreeting {
    param([string]$Name)
    "Hello, $Name"
}

try {
    Get-Item -LiteralPath '.\sample.txt' -ErrorAction Stop
}
catch {
    Write-Error "Could not read file: $($_.Exception.Message)"
}
```

Use `-LiteralPath` when a path should be treated literally. Validate external input. Do not build executable PowerShell code from untrusted strings or use `Invoke-Expression` on untrusted data.

## 5. Windows Event Logs and Sysmon

The Event Viewer GUI and PowerShell can inspect logs. Common channels include `System`, `Application` and `Security`.

```powershell
Get-WinEvent -ListLog * | Select-Object -First 20 LogName, RecordCount
Get-WinEvent -LogName System -MaxEvents 20 |
    Select-Object TimeCreated, Id, LevelDisplayName, ProviderName, Message
```

Learn to interpret an event in context: timestamp, host, user, provider, event ID, process and surrounding events. An event ID alone rarely proves malicious activity. Sysmon adds detailed telemetry when appropriately configured; it is not a SIEM by itself.

Free reference: [Microsoft Sysinternals / Sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon).

## 6. Windows identity and Active Directory preview

Know these terms before studying AD security:

- **Domain:** centrally managed identity and policy boundary.
- **Domain controller (DC):** server providing directory and authentication services.
- **Active Directory Domain Services (AD DS):** directory service storing objects such as users, groups and computers.
- **LDAP:** protocol used to query and modify directory information, subject to access controls.
- **Kerberos:** ticket-based network authentication protocol.
- **NTLM:** older Windows challenge-response authentication family; understand its role and security limitations.
- **Group Policy:** central configuration and policy mechanism.
- **Service accounts and managed service accounts:** identities used by services; permissions and credential handling must be tightly controlled.
- **SID:** security identifier used to identify security principals.

Do not experiment with a real college, workplace or public domain. Build or use a dedicated lab with permission.

## 7. Security principles for Windows

- Use a standard account for daily work; elevate only when necessary.
- Keep Windows and applications patched.
- Enable host firewall and endpoint protection.
- Use MFA for supported accounts.
- Restrict local administrator membership.
- Use unique credentials and a password manager.
- Enable useful logging and protect log retention.
- Review startup items, services and scheduled tasks.
- Back up important data and test restoration.
- Avoid disabling security tools to make a lab easier; isolate the lab instead.

## 8. Practice sequence

1. Run the read-only CMD commands in section 3 and explain each output.
2. Repeat system inventory using PowerShell.
3. Export a small list of running processes to CSV.
4. Inspect a few System events and write a short timeline.
5. Learn Windows file permissions and inspect ACLs on a test folder using `Get-Acl`.
6. Later, use a dedicated Windows Server/AD lab to study domain objects and policies.

## Free resources

- [Microsoft Learn](https://learn.microsoft.com/training/)
- [PowerShell documentation](https://learn.microsoft.com/powershell/)
- [PowerShell learning resources](https://learn.microsoft.com/powershell/scripting/learn/ps101/00-introduction)
- [Windows security documentation](https://learn.microsoft.com/windows/security/)
- [Sysinternals Suite](https://learn.microsoft.com/sysinternals/)
- [UnderTheWire PowerShell wargames](https://underthewire.tech/)
- [HTB Academy](https://academy.hackthebox.com/catalogue) — check which Windows/AD modules are free
