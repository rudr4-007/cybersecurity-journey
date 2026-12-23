# Advanced Cybersecurity Specialisations — Study Map

Do not attempt all these at once. Build broad foundations, then select two or three areas for deep expertise.

## 1. Exploit development

Prerequisites: C, assembly, OS internals, memory layout, debugging and secure coding. Study memory-corruption classes, stack/heap behaviour, fuzzing, crash triage, mitigations (ASLR, NX, canaries, PIE, RELRO), calling conventions and safe proof-of-concept development. Practise in purpose-built training environments.

Resources: [pwn.college](https://pwn.college/), [ROP Emporium](https://ropemporium.com/), [OpenSecurityTraining2](https://p.ost2.fyi/), [Exploit Education](https://exploit.education/).

## 2. Reverse engineering

Learn assembly, executable formats (PE/ELF), disassembly, decompilation, debugging, symbols, imports and control flow. Tools include Ghidra, radare2 and debuggers. Analyse software you own or are authorised to inspect.

Resources: [Ghidra](https://ghidra-sre.org/), [OpenSecurityTraining2](https://p.ost2.fyi/), [crackmes.one](https://crackmes.one/).

## 3. Mobile security

Android: app components, APK format, manifests, permissions, intents, storage, network security configuration, certificate validation, WebView and secure IPC. iOS: app sandbox, entitlements, Keychain, code signing and network controls. Use test apps/emulators and OWASP MASVS/MSTG.

Resources: [OWASP MAS](https://mas.owasp.org/), [Android security docs](https://developer.android.com/privacy-and-security), [Apple Platform Security](https://support.apple.com/guide/security/welcome/web).

## 4. IoT and embedded security

Learn embedded Linux, microcontrollers, firmware images, bootloaders, secure boot, update signing, debug interfaces, serial protocols and device identity. Use devices you own and consider physical safety before testing hardware.

Resources: [OWASP IoT](https://owasp.org/www-project-internet-of-things/), [NIST IoT cybersecurity](https://www.nist.gov/programs-projects/nist-cybersecurity-iot-program).

## 5. Wireless security

Learn 802.11 frames, WPA2/WPA3, authentication, enterprise 802.1X/EAP, rogue AP risk and wireless monitoring. Practise only on your own access point or in an explicit lab. Never disrupt neighbours' networks.

Resources: [Wi-Fi Alliance](https://www.wi-fi.org/), [Wireshark WLAN wiki](https://wiki.wireshark.org/Wi-Fi).

## 6. OT/ICS security

Industrial control systems have safety and availability requirements. Learn Purdue model concepts, PLCs, SCADA, industrial protocols, segmentation, asset inventory, change management and incident response. Never scan/test live industrial systems without specialist authorisation and safety planning.

Resources: [CISA ICS resources](https://www.cisa.gov/topics/industrial-control-systems), [NIST SP 800-82](https://csrc.nist.gov/pubs/sp/800/82/r3/final).

## 7. AI and machine-learning security

Study prompt injection, indirect prompt injection, unsafe tool use, data leakage, insecure output handling, training-data risks, model supply chain, evaluation and agent permissions. Treat model output as untrusted input. Apply least privilege to tools and protect secrets/context.

Resources: [OWASP Top 10 for LLM Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/), [MITRE ATLAS](https://atlas.mitre.org/), [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework).

## 8. Threat intelligence

Learn collection, validation, analysis, confidence, source reliability, indicators, TTPs, intelligence requirements and sharing formats such as STIX/TAXII. Avoid treating an IOC as definitive attribution.

Resources: [MITRE ATT&CK](https://attack.mitre.org/), [CISA advisories](https://www.cisa.gov/news-events/cybersecurity-advisories), [OASIS STIX](https://www.oasis-open.org/standard/stix/).
