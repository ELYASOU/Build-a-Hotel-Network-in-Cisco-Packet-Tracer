# Build a Hotel Network in Cisco Packet Tracer

Project notes and evidence for a hotel network implementation in Cisco Packet Tracer.

## Project parts

1. [VLANs and switch trunks](docs/01-vlans-and-trunks.md)
2. [Access ports, SVIs, inter-VLAN routing, and STP](docs/02-access-svis-and-stp.md)
3. [DHCP, client testing, and server setup](docs/03-dhcp-and-server.md)
4. [External routing and DNS](docs/04-routing-and-dns.md)

## Addressing summary

| Network | Gateway | Mask |
|---|---|---|
| `192.168.10.0/24` | `192.168.10.1` | `255.255.255.0` |
| `192.168.20.0/24` | `192.168.20.1` | `255.255.255.0` |
| `192.168.30.0/24` | `192.168.30.1` | `255.255.255.0` |
| `192.168.40.0/24` | `192.168.40.1` | `255.255.255.0` |
| `192.168.99.0/24` | `192.168.99.1` | `255.255.255.0` |

External/edge addressing visible in the latest screenshots:

| Interface or host | Address | Mask |
|---|---|---|
| `EDGE-R1 Gig0/0` | `203.0.113.2` | `255.255.255.252` |
| `EDGE-R1` route to DNS/DNS server network | `192.51.100.0/24` | `255.255.255.0` |
| DNS server | `192.51.100.2` | `255.255.255.0` |
| Hotel website DNS name | `www.hoteltest.com` | A record → `198.51.100.2` |

> Documentation reservations and external addresses in the `203.0.113.0/24` and `198.51.100.0/24` ranges are used here exactly as shown in Packet Tracer evidence. In public real-world plans, use assigned addressing; these documentation prefixes are reserved for examples.

## Evidence note

The files in `images/` are text recreations or simplified diagrams based on the screenshots supplied in the project conversation. They are not original binary PNG/JPG exports.
