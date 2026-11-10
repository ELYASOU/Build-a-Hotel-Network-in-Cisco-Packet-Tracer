# Build a Hotel Network in Cisco Packet Tracer

Project notes and evidence for building a hotel network in Cisco Packet Tracer. Each implementation part below includes the relevant commands followed immediately by its evidence image.

## Project parts

1. [Create VLANs and configure trunks](docs/01-vlans-and-trunks.md)
2. [Configure access ports, SVIs, inter-VLAN routing, and STP root](docs/02-access-svis-and-stp.md)

## Addressing summary

| VLAN | Network | Gateway | Mask |
|---:|---|---|---|
| 10 | `192.168.10.0/24` | `192.168.10.1` | `255.255.255.0` |
| 20 | `192.168.20.0/24` | `192.168.20.1` | `255.255.255.0` |
| 30 | `192.168.30.0/24` | `192.168.30.1` | `255.255.255.0` |
| 40 | `192.168.40.0/24` | `192.168.40.1` | `255.255.255.0` |
| 99 | `192.168.99.0/24` | `192.168.99.1` | `255.255.255.0` |

VLAN 999 is the native VLAN shown on the core trunks; no SVI or IP address for VLAN 999 was shown.

## Evidence note

The images in `images/` are SVG transcriptions/recreations of the screenshots, not the original screenshot files. They are placed beside the corresponding commands in the documentation. The editable Packet Tracer `.pkt` file has not yet been added.
