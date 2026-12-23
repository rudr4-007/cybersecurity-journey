# IoT, Firmware and Embedded Systems Security

## IoT architecture

An IoT system can include sensor/device hardware, microcontroller or embedded Linux, firmware, bootloader, network radio, mobile app, cloud API, device identity, update server and operational dashboard. Security must cover every component and lifecycle stage from manufacturing through decommissioning.

## Common weaknesses

Default/shared passwords, hard-coded credentials, exposed debug interfaces, insecure update packages, unsigned firmware, outdated libraries, plaintext protocols, weak device identity, open management ports, poor network segmentation, excessive permissions, privacy leakage and unsupported devices.

## Hardware and firmware concepts

Understand microcontrollers, SoCs, flash, RAM, boot ROM, bootloader, memory-mapped I/O, UART, SPI, I2C, JTAG/SWD, GPIO and secure elements. Firmware images may contain headers, partitions, filesystems, kernel, root filesystem, configuration and certificates. Binwalk can identify/extract embedded structures; results must be validated.

## Secure boot and updates

Secure boot verifies boot components before execution, usually through a chain of trust rooted in protected hardware/ROM keys. Firmware updates should be signed, authenticated, versioned, rollback-protected where appropriate and delivered securely. Update recovery must avoid bricking and define key revocation/rotation.

## Device identity and communication

Prefer unique per-device credentials or certificates over fleet-wide shared secrets. Use TLS with proper validation, mutual TLS where appropriate, secure provisioning and key storage. MQTT, CoAP and proprietary protocols require authentication, authorization, topic/resource access controls, replay handling and broker hardening.

## Embedded Linux

Review users, services, filesystem permissions, init system, kernel modules, package composition, update mechanism, SSH/debug access and logging. Build minimal images, remove unused components, run services with least privilege and patch dependencies.

## Safe assessment

Use your own devices, vendor-provided firmware images or dedicated labs. Preserve original firmware; hash it; document device model/version; isolate devices; avoid RF or physical tests that affect other users. Do not extract or publish private credentials from real devices.
