# Build a Hotel Network in Cisco Packet Tracer

Project notes and evidence for building a hotel network in Cisco Packet Tracer. Each implementation part includes its commands/configuration followed by related evidence.

## Project parts

1. [Create VLANs and configure trunks](docs/01-vlans-and-trunks.md)
2. [Configure access ports, SVIs, inter-VLAN routing, and STP root](docs/02-access-svis-and-stp.md)
3. [Configure DHCP, test client addressing, and configure the server](docs/03-dhcp-and-server.md)

## Addressing summary

| VLAN | Purpose shown | Network | Gateway | Mask |
|---:|---|---|---|---|
| 10 | Reception area | `192.168.10.0/24` | `192.168.10.1` | `255.255.255.0` |
| 20 | Manager office | `192.168.20.0/24` | `192.168.20.1` | `255.255.255.0` |
| 30 | Guest Wi-Fi | `192.168.30.0/24` | `192.168.30.1` | `255.255.255.0` |
| 40 | Server network | `192.168.40.0/24` | `192.168.40.1` | `255.255.255.0` |
| 99 | Management | `192.168.99.0/24` | `192.168.99.1` | `255.255.255.0` |

VLAN 999 is the native VLAN shown on the core trunks; no SVI/IP address for VLAN 999 was shown. DHCP pools are configured on `L3-CORE-SW`; the server is statically addressed as `192.168.40.10/24` in the latest evidence.

## Evidence note

Files in `images/` are readable SVG transcriptions or simplified recreations based on screenshots shared in the conversation, not the original screenshot files. The editable Packet Tracer `.pkt` file has not yet been added.
