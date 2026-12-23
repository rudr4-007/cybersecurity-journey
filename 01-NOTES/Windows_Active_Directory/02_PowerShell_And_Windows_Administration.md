# PowerShell, CMD and Windows Administration

## PowerShell pipeline model

PowerShell passes .NET objects through the pipeline, not merely text strings. `Get-Command`, `Get-Help`, `Get-Member` and `Format-List` help inspect commands and object properties.

```powershell
Get-Process | Where-Object CPU -gt 100 | Sort-Object CPU -Descending
Get-Service | Where-Object Status -eq 'Running' | Select-Object Name,DisplayName
Get-ChildItem -Path C:\Logs -File | Where-Object Length -gt 1MB
```

Use `Select-Object` to choose properties, `Where-Object` to filter and `ForEach-Object` to transform. Formatting cmdlets are for presentation; do not format objects early if later pipeline stages need structured properties.

## Variables, types and functions

PowerShell variables use `$name`. Functions can define parameters, validation attributes, pipeline input, output streams and error behaviour. Use approved verbs and comment-based help for reusable functions.

```powershell
function Get-LabFileHash {
    [CmdletBinding()]
    param([Parameter(Mandatory)][string]$Path)
    if (-not (Test-Path -LiteralPath $Path -PathType Leaf)) {
        throw "File not found: $Path"
    }
    Get-FileHash -LiteralPath $Path -Algorithm SHA256
}
```

## Error handling

PowerShell has terminating and non-terminating errors. `-ErrorAction Stop` can make certain cmdlet errors catchable. Use `try/catch/finally`, `$ErrorActionPreference` deliberately, and preserve error details without exposing secrets. Do not suppress errors during security administration.

## Modules and remoting

Modules package commands and metadata. Use `Get-Module -ListAvailable`, `Import-Module`, `Find-Module` (where repository use is allowed) and verify publisher/source. PowerShell remoting uses WinRM or SSH transport depending on configuration. Secure remoting with authentication, encryption, host restrictions, JEA (Just Enough Administration) and least privilege. Avoid broad TrustedHosts configuration.

## Execution policy

Execution policy helps control script loading but is not a security boundary; a determined user can bypass it. Use code signing, application control (WDAC/AppLocker), constrained administration, logging, endpoint protection and least privilege for stronger controls.

## CMD basics

Useful commands include `dir`, `cd`, `copy`, `move`, `type`, `findstr`, `where`, `whoami`, `ipconfig /all`, `route print`, `arp -a`, `netstat -ano`, `tasklist`, `sc query`, `wevtutil` and `schtasks`. CMD is text-oriented and has different quoting/expansion rules from PowerShell.

## System inventory

```powershell
Get-ComputerInfo
Get-CimInstance Win32_OperatingSystem
Get-CimInstance Win32_ComputerSystem
Get-LocalUser
Get-LocalGroup
Get-LocalGroupMember Administrators
Get-NetFirewallProfile
Get-MpComputerStatus
```

Some commands require administrator permissions or modules/editions. Record OS build, patch level, security controls, installed software, listeners, local admin membership, scheduled tasks and remote management configuration.

## Secure PowerShell practice

Do not embed passwords in scripts or command lines. Use SecretManagement or a managed credential vault where suitable, with secure backend controls. Avoid `Invoke-Expression` on untrusted strings, validate paths, use `-LiteralPath`, quote values, protect transcripts, review downloaded scripts and restrict the CI/automation identity. Use `Set-StrictMode` for development quality, not as a complete security control.
