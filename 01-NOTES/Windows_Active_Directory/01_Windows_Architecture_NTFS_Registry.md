# Windows Architecture, NTFS, Registry, Processes and Services

## Windows architecture

Modern Windows uses a hybrid kernel architecture. User-mode applications call Win32/Windows APIs; system libraries transition through system-call interfaces into kernel mode. The kernel executive manages objects, processes, threads, memory, I/O, security references and scheduling. Drivers operate at different privilege levels and can expose high-impact attack surface.

Important components include the Windows kernel, HAL, Executive, Object Manager, Memory Manager, I/O Manager, Security Reference Monitor, Configuration Manager, Win32 subsystem, Service Control Manager and logon subsystems. Exact architecture differs by Windows client/server release.

## User and kernel mode

User-mode processes have virtual address spaces and restricted permissions. Kernel-mode drivers and kernel components have high privilege. A kernel vulnerability can compromise the system. Driver signing, Secure Boot, HVCI/Memory Integrity, attack-surface reduction, patching and least-privileged service design are important controls.

## Processes, threads and handles

A process owns an address space, token, handles and threads. A thread is a schedulable unit. A handle is a reference to a kernel object with granted access rights. Process IDs are reused; correlate PID with creation time and image path. Parent-child process trees are valuable detection context but can be affected by process creation mechanisms and telemetry gaps.

PowerShell:

```powershell
Get-Process | Sort-Object CPU -Descending | Select-Object -First 10
Get-Service | Where-Object Status -eq 'Running'
Get-NetTCPConnection | Select-Object -First 20
Get-CimInstance Win32_OperatingSystem
```

## Windows services

The Service Control Manager starts and controls services. Service configuration includes binary path, account, start type, dependencies, recovery actions and security descriptor. Services running as LocalSystem have broad authority. Prefer virtual service accounts, managed service accounts or restricted identities when suitable. Review service executable and configuration ACLs to prevent unauthorised modification.

Commands:

```powershell
Get-Service
Get-CimInstance Win32_Service | Select-Object Name,StartName,State,PathName
sc.exe query
sc.exe qc <ServiceName>
```

## NTFS

NTFS supports files/directories, security descriptors, ACLs, alternate data streams, journaling, compression, encryption features, quotas, reparse points and hard links. Discretionary ACLs control access for users/groups. A DACL grants or denies rights; a SACL defines auditing. ACE order and inheritance matter. Do not simplify ACL review to “the folder is private”; check inherited and explicit entries and effective access.

## Alternate Data Streams and reparse points

NTFS alternate data streams can store named streams associated with a file. They may be abused to hide data or complicate investigations. Reparse points include symbolic links and junctions; they can redirect file operations. Forensically inspect unexpected streams and links in context; not every instance is malicious.

## Registry

The Registry is a hierarchical configuration database. Common hives include HKLM (machine), HKCU (current user), HKCR (class registration view), HKU (users) and HKCC (hardware profile view). It stores service settings, application configuration, associations, policies and many persistence-related artefacts. Registry ACLs govern access; changes can affect startup, security and application behaviour.

PowerShell:

```powershell
Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion'
Get-ChildItem 'HKCU:\Software' | Select-Object -First 10
```

Do not edit registry keys blindly. Export relevant keys, understand policy ownership and have recovery options.

## Windows security controls

Windows Defender, Firewall, Defender for Endpoint (licensing varies), UAC, AppLocker/WDAC, Credential Guard, BitLocker, Secure Boot, SmartScreen, ASR rules and Windows LAPS have different roles and availability by edition. Configure centrally, monitor tampering and test compatibility.

## File and disk encryption

BitLocker protects data at rest when powered off or locked; protect recovery keys and escrow them securely. EFS is file-level encryption with certificate/key management requirements. Neither protects data from an already-authorised compromised process while files are decrypted and accessible.
