# Build a Hotel Network in Cisco Packet Tracer

A Cisco Packet Tracer project documenting the design and implementation of a hotel network.

## Project progress

1. [VLANs and switch trunking](docs/01-vlans-and-trunks.md)
2. [Access ports, inter-VLAN routing, and STP root](docs/02-access-svis-and-stp.md)

## Repository structure

- `docs/` — implementation notes, addressing, and verification
- `images/` — screenshot transcriptions/recreations based on the Packet Tracer captures shared for this project
- `configs/` — device configuration exports (to be added)
- `packet-tracer/` — Packet Tracer `.pkt` file (to be added)

## Current design details

- VLANs observed: 10, 20, 30, 40, 99, and 999
- Native VLAN observed on core trunks: 999
- Subnet mask for VLAN SVI networks: `255.255.255.0` (`/24`)
- Management SVI: VLAN 99, `192.168.99.1/24`
- Inter-VLAN SVIs observed on `L3-CORE-SW`: VLANs 10/20/30/40 with `192.168.<VLAN>.1/24`
- Inter-VLAN routing enabled with `ip routing`
- `L3-CORE-SW` configured as STP root primary for VLANs 10, 20, 30, 40, 99, and 999

Department names, DHCP details, and the original editable Packet Tracer project file remain to be documented/added.
