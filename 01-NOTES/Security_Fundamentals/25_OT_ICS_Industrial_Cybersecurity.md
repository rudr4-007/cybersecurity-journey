# OT and Industrial Control Systems Cybersecurity

## OT/ICS overview

Operational Technology monitors or controls physical processes. Industrial Control Systems include PLCs, RTUs, DCS, SCADA, HMIs, historians, engineering workstations, safety instrumented systems and field devices. Availability, integrity and safety often dominate confidentiality. A cyber event can have physical consequences.

## Architecture

A simplified industrial environment may include enterprise IT, an industrial DMZ, supervisory control, control networks, cell/area zones and field devices. Purdue-style models are often used for discussion, but real architectures vary. Understand data flows, engineering access, vendor remote access, safety boundaries and dependencies.

## Protocols

Industrial protocols include Modbus, DNP3, OPC UA, PROFINET, EtherNet/IP and vendor-specific protocols. Some legacy protocols have limited native authentication/encryption. Secure deployment relies on segmentation, gateways, authenticated/encrypted variants where supported, command monitoring, physical controls and strict engineering access.

## Safety and availability

Do not run active vulnerability scans, fuzzers, exploit tests, disruptive discovery or configuration changes on production OT without explicit plant-owner authorisation, hazard analysis and a tested procedure. Even apparently harmless probes can affect fragile or safety-critical devices. Use simulators, testbeds and vendor training ranges.

## Defensive controls

Maintain complete asset inventory and firmware versions; segment IT/OT and engineering access; use industrial DMZs; control remote vendor access; use jump hosts/MFA; restrict removable media; monitor protocol/function codes; apply allowlisting where feasible; maintain offline tested backups; patch via change windows; monitor safety-system separation; and coordinate with engineering/safety teams.

## Incident response

Prioritise human safety and process stability. Coordinate with plant operations, engineering, safety officers, incident response and vendors. Preserve logs and configuration state while avoiding unsafe actions. Recovery must validate physical process state, not only IT service availability.

## References

CISA ICS advisories and training, MITRE ATT&CK for ICS, vendor security guidance and applicable industrial safety standards.
