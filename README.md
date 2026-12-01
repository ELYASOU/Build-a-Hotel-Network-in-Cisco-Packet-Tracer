# Hotel Network Design and Implementation — Cisco Packet Tracer

A small enterprise-style hotel network built in **Cisco Packet Tracer**. The project separates hotel departments and guest wireless access into VLANs, uses a Layer 3 core switch for inter-VLAN routing, and documents the supporting network services and access controls.

## Network topology

![Hotel network topology](images/evidence/hotel-network-topology.webp)
![Uploading Pasted image.png…]()


The diagram shows the reception area, manager office, guest floors, server network, access switches, Layer 3 core, and the upstream router path. The management VLAN is documented in the addressing plan even though it is not labelled in this topology view.

## Main features

- VLAN segmentation for reception, management, guest Wi-Fi, hotel servers, and network management.
- 802.1Q trunks, Layer 3 SVIs, inter-VLAN routing, and Spanning Tree root selection.
- DHCP scopes for client VLANs, a statically addressed server, and HTTP/HTTPS services.
- Static routing, edge routing/NAT, and DNS A-record documentation.
- An extended ACL intended to restrict guest access to internal hotel networks.
- Guest wireless settings using WPA2-PSK and AES.
- Switch port security using sticky MAC learning, a one-MAC limit, and restrict-mode violations.
- SSH management using a local privileged account, RSA 2048-bit keys, and an IP-based management ACL.

## VLAN and IPv4 addressing plan

| VLAN | Purpose | Network | Default gateway |
|---:|---|---|---|
| 10 | Reception / Front Desk | `192.168.10.0/24` | `192.168.10.1` |
| 20 | Manager Office | `192.168.20.0/24` | `192.168.20.1` |
| 30 | Guest Wi-Fi | `192.168.30.0/24` | `192.168.30.1` |
| 40 | Hotel servers / services | `192.168.40.0/24` | `192.168.40.1` |
| 99 | Network management | `192.168.99.0/24` | `192.168.99.1` |

The core-to-edge transit network is `10.0.0.0/30` (`L3-CORE-SW: 10.0.0.2`, `EDGE-R1: 10.0.0.1`). The project documentation also records the DNS server at `192.51.100.2`.

## Documentation

Follow the chapters in order:

1. [VLANs and switch trunks](docs/01-vlans-and-trunks.md)
2. [Access ports, SVIs, inter-VLAN routing, and STP](docs/02-access-svis-and-stp.md)
3. [DHCP, client testing, and server setup](docs/03-dhcp-and-server.md)
4. [External routing and DNS](docs/04-routing-and-dns.md)
5. [Guest network ACL](docs/05-guest-acl.md)
6. [Guest wireless configuration](docs/06-wireless-configuration.md)
7. [Switch port security](docs/07-port-security.md)
8. [SSH remote management](docs/08-ssh-management.md)

## Useful verification commands

Run these on the relevant Packet Tracer devices after configuration:

```text
show vlan brief
show interfaces trunk
show ip interface brief
show ip route
show ip dhcp pool
show ip dhcp binding
show access-lists
show port-security
show port-security address
show ip ssh
show running-config
```

For end-to-end validation, test DHCP from clients in each configured pool, inter-VLAN access, guest isolation, DNS name resolution, website reachability, wireless client association, and SSH access from both permitted and non-permitted networks. A configuration screenshot proves that a setting was entered; it does not by itself prove every end-to-end test passed.

## Repository structure

```text
.
├── README.md
├── docs/
│   ├── 01-vlans-and-trunks.md
│   ├── 02-access-svis-and-stp.md
│   ├── 03-dhcp-and-server.md
│   ├── 04-routing-and-dns.md
│   ├── 05-guest-acl.md
│   ├── 06-wireless-configuration.md
│   ├── 07-port-security.md
│   └── 08-ssh-management.md
└── images/
    ├── evidence/
    │   ├── hotel-network-topology.webp
    │   ├── guest-acl.png
    │   ├── guest-wireless.webp
    │   ├── switch-port-security.png
    │   └── ssh-management.png
    └── (supporting SVG diagrams)
```

## Notes

- Screenshots containing passwords have been redacted before being committed. Use private, unique credentials in your own Packet Tracer file; do not publish reusable passwords or Wi-Fi keys.
- The screenshots document configuration evidence. In particular, see the SSH chapter for a command typo visible at the end of the supplied capture and the ACL chapter for the verification needed to confirm that the ACL is attached to the guest VLAN.
- The current repository contains the documentation and evidence images; the Packet Tracer `.pkt` simulation file is not included yet.
- The external documentation prefixes shown in the project (such as `203.0.113.0/24` and `198.51.100.0/24`) are example/documentation ranges, not public addressing to use on a live network.
