# Hotel Network Design and Implementation — Cisco Packet Tracer

A complete small-enterprise hotel network built in **Cisco Packet Tracer**. Hotel departments and guest Wi-Fi are separated into VLANs, a Layer 3 core switch routes between them, and the lab adds DHCP, a local server, external routing with DNS, guest access control (ACL), secure wireless, switch port security, and SSH-only remote management.

**Status: complete.** Every configuration stage is documented in a short chapter under [`docs/`](docs/), with screenshot evidence in [`images/evidence/`](images/evidence/).

## Network topology

![Hotel network topology](images/evidence/hotel-network-topology.png)

What the topology shows:

- An upstream path with a server (`Server-PT`) and two ISR 2911 routers toward the internet.
- A Catalyst 3560-24PS Layer 3 core switch providing inter-VLAN routing for all internal networks.
- Two Catalyst 2950-24 access switches connected to the core with 802.1Q trunks.
- End-user areas: the **manager office** (PCs and printer) and the **reception** front desk.
- Access points labeled **GUEST FLOOR 1** and **GUEST FLOOR 2** serving the guest Wi-Fi VLAN.

The management VLAN (99) is included in the addressing plan but is not labeled in this topology view.

## Key features

- **Segmentation** — five VLANs: reception, manager office, guest Wi-Fi, hotel servers, and network management.
- **Switching** — 802.1Q trunks, access ports, Layer 3 SVIs, inter-VLAN routing, and Spanning Tree root placement.
- **Services** — DHCP pools for client VLANs, a statically addressed server with HTTP/HTTPS, and documented DNS records.
- **Routing** — static routes toward the edge and edge routing/NAT for internet access.
- **Guest security** — an extended ACL (`GUEST-IN`) that allows DHCP and internet access while blocking every internal network.
- **Wireless** — `Hotel-Guest` SSID with WPA2-PSK/AES on the 5 GHz band.
- **Port security** — sticky MAC learning, one MAC per port, and restrict violation mode on access ports.
- **Management** — SSH-only VTY access with a local privileged account, RSA-2048 keys, and a management ACL limited to admin subnets.

## VLAN and IPv4 addressing plan

| VLAN | Purpose | Network | Default gateway |
|---:|---|---|---|
| 10 | Reception / front desk | `192.168.10.0/24` | `192.168.10.1` |
| 20 | Manager office | `192.168.20.0/24` | `192.168.20.1` |
| 30 | Guest Wi-Fi | `192.168.30.0/24` | `192.168.30.1` |
| 40 | Hotel servers / services | `192.168.40.0/24` | `192.168.40.1` |
| 99 | Network management | `192.168.99.0/24` | `192.168.99.1` |

The core-to-edge transit link is `10.0.0.0/30` (`L3-CORE-SW` at `10.0.0.2`, `EDGE-R1` at `10.0.0.1`). The external DNS server documented in the lab is `192.51.100.2`.

## Documentation chapters

| Part | Chapter | Covers |
|---:|---|---|
| 1 | [VLANs and switch trunks](docs/01-vlans-and-trunks.md) | VLAN database, access ports, 802.1Q trunks. |
| 2 | [Access ports, SVIs, and STP](docs/02-access-svis-and-stp.md) | SVIs on the core, inter-VLAN routing, spanning-tree root. |
| 3 | [DHCP and server setup](docs/03-dhcp-and-server.md) | DHCP pools, client lease tests, HTTP/HTTPS server. |
| 4 | [External routing and DNS](docs/04-routing-and-dns.md) | Static routes, edge NAT, DNS A records. |
| 5 | [Guest network ACL](docs/05-guest-acl.md) | `GUEST-IN` extended ACL isolating guests from internal networks. |
| 6 | [Guest wireless configuration](docs/06-wireless-configuration.md) | `Hotel-Guest` SSID, WPA2-PSK/AES, 5 GHz channel and range. |
| 7 | [Switch port security](docs/07-port-security.md) | Sticky MAC, one MAC per port, restrict mode. |
| 8 | [SSH remote management](docs/08-ssh-management.md) | Local account, RSA-2048, management ACL, SSH-only VTY. |

## Evidence screenshots

| Screenshot | Shows |
|---|---|
| [Topology](images/evidence/hotel-network-topology.png) | Full Packet Tracer hotel network topology. |
| [Guest ACL](images/evidence/guest-acl.png) | `GUEST-IN` extended ACL on `L3-CORE-SW`. |
| [Guest wireless](images/evidence/guest-wireless.png) | `Hotel-Guest` access-point settings (WPA2-PSK, AES). |
| [Port security](images/evidence/switch-port-security.png) | Sticky-MAC port security on `SW-A`. |
| [SSH management](images/evidence/ssh-management.png) | SSH account, RSA key, management ACL, and VTY setup. |

## Verification

Useful commands to run on the relevant devices after configuration:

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

End-to-end checks: DHCP leases from every pool, inter-VLAN reachability, guest isolation (VLANs 10, 20, 40, and 99 unreachable while DHCP and internet access work), DNS resolution, website reachability, wireless client association, and SSH access permitted from management subnets only. A screenshot proves that a configuration was entered; it does not by itself prove that every end-to-end test passed.

## Repository structure

```text
.
├── README.md
├── docs/                  # 8 configuration chapters
└── images/
    ├── evidence/          # real Packet Tracer screenshots
    └── *.svg              # supporting diagrams
```

## Notes

- **Credentials:** the SSH account secret is masked in the committed screenshot. The guest Wi-Fi passphrase is intentionally visible because it is the credential hotel guests would receive. Both are lab-only values — replace them in your own copy.
- **Capture corrections:** the SSH capture contains a rejected `access-calss` typo (correct command: `access-class`) and an initial `modulus 2058` attempt (corrected to `2048`); the ACL capture contains duplicated deny lines. The chapters document the corrected commands.
- **`.pkt` file:** the Packet Tracer simulation file will be added in a follow-up commit.
- **Addressing:** external prefixes such as `203.0.113.0/24` and `198.51.100.0/24` are documentation ranges (RFC 5737), not real public addressing.
