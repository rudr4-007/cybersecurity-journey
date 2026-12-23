# Hardware Security, Secure Boot, Debug Interfaces and Side Channels

## Hardware trust roots

Hardware security uses processors, secure elements, TPMs, HSMs, fuses, boot ROM, isolated execution environments and measured boot to establish trust. A root of trust is a component whose integrity is assumed or protected at the beginning of a chain. A weak root invalidates later verification.

## TPM and measured boot

A Trusted Platform Module can protect keys and record measurements in Platform Configuration Registers (PCRs). Measured boot records component measurements; attestation can allow a verifier to evaluate platform state. Measurement is not the same as enforcement: a measured bad component may still run unless policy blocks it.

## Secure boot

Secure Boot verifies signatures on boot components according to platform policy. Key hierarchy, revocation databases, update mechanisms and recovery procedures must be protected. A signed component can still be vulnerable; signatures authenticate publisher/integrity, not safety.

## Debug and manufacturing interfaces

UART, JTAG and SWD support diagnostics and firmware development. Exposed or unlocked debug interfaces can reveal memory or alter device state. Production designs should disable, lock or authenticate debug access, protect test pads and control manufacturing credentials. Physical protection and lifecycle controls matter.

## Side channels

Timing, power, electromagnetic emissions, cache behaviour, branch prediction and fault injection can reveal or alter computations. Countermeasures may include constant-time code, masking, blinding, hardware isolation, fault detection and physical shielding. The right mitigation depends on attacker capability and device environment.

## Supply-chain and physical security

Threats include counterfeit components, malicious firmware, hardware implants, key extraction, board tampering and insecure manufacturing provisioning. Use component traceability, secure manufacturing, signed firmware, hardware identity, tamper evidence and secure disposal.

## Responsible lab work

Learn interfaces using development boards and test devices you own. Do not probe production devices, bypass access controls or extract keys from third-party hardware. Equipment and physical testing may have costs; use simulators and published training material first.
