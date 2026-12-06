# Build a Hotel Network in Cisco Packet Tracer

A documented Packet Tracer hotel network project covering VLAN segmentation, switching, routing, DHCP, wireless guest access, access control, and management security.

## Project status

The network design is complete in Packet Tracer according to the project screenshots. The editable `.pkt` file and original screenshot files are not included yet; see [packet-tracer/](packet-tracer/README.md) for where to upload the project file. The SVG evidence under `images/` is a text-based recreation/transcription, not the original screenshot.

## Project parts
<img width="1681" height="823" alt="image" src="https://github.com/user-attachments/assets/54c07cc1-dc4f-4ce0-8353-05b45890e7e2" />


| Part | Contents |
|---|---|
| [01 — VLANs and trunks](docs/01-vlans-and-trunks.md) | VLANs, native VLAN 999, 802.1Q trunks |
| [02 — Access, routing, and STP](docs/02-access-svis-and-stp.md) | Access ports, SVI gateways, inter-VLAN routing, spanning-tree root |
| [03 — DHCP and server](docs/03-dhcp-and-server.md) | DHCP pools, client lease verification, server address, HTTP/HTTPS |
| [04 — Edge routing and DNS](docs/04-routing-and-dns.md) | Routed links, static routes, NAT, DNS A record |
| [05 — ACL, wireless, port security, and SSH](docs/05-acl-wireless-port-security-ssh.md) | Latest security and wireless configuration notes |

## VLAN and IP address plan

| VLAN | Purpose from topology | Network | Gateway | Mask |
|---:|---|---|---|---|
| 10 | Reception area | `192.168.10.0/24` | `192.168.10.1` | `255.255.255.0` |
| 20 | Manager office | `192.168.20.0/24` | `192.168.20.1` | `255.255.255.0` |
| 30 | Guest Wi-Fi | `192.168.30.0/24` | `192.168.30.1` | `255.255.255.0` |
| 40 | Server network | `192.168.40.0/24` | `192.168.40.1` | `255.255.255.0` |
| 99 | Management | `192.168.99.0/24` | `192.168.99.1` | `255.255.255.0` |
| 999 | Native VLAN | No SVI shown | — | — |

## Key services and configuration notes

- Core switch: `L3-CORE-SW`; inter-VLAN routing enabled.
- DHCP: pools shown for VLANs 10, 20, and 30.
- Server: static `192.168.40.10/24`; HTTP and HTTPS enabled.
- Guest wireless: SSID `Hotel-Guest`, WPA2-PSK with AES. The passphrase visible in the screenshot is intentionally omitted from this public documentation; rotate it because it was exposed in the image.
- DNS: `www.hoteltest.com` A record shown as `198.51.100.2`; DNS server shown as `192.51.100.2`.
- ACL, port-security, and SSH details are documented in Part 05. Confirm ACL attachment/direction and SSH credentials against the `.pkt` configuration before relying on them.

## Download the Packet Tracer project

The `.pkt` file has not been uploaded yet. Once uploaded, its download instructions and file link will appear in [packet-tracer/README.md](packet-tracer/README.md). To let everyone download it, this repository must be public; it is currently private.

## Repository layout

```text
docs/                 Implementation notes, commands, and verification
images/               SVG evidence recreations and image index
configs/              Sanitized device configuration exports (add when ready)
packet-tracer/        Packet Tracer project download location
```

## Verification checklist

- [ ] VLANs and trunks carry only the required VLANs; native VLAN matches at both ends.
- [ ] SVI gateways are up and inter-VLAN routing works as intended.
- [ ] DHCP clients obtain the correct address, gateway, and DNS settings.
- [ ] Server is reachable and HTTP/HTTPS work from authorized networks.
- [ ] Guest wireless clients join the intended guest VLAN and are isolated as required.
- [ ] ACL behavior has been tested from each relevant source/destination; ACL is applied on the intended interface and direction.
- [ ] Port-security is enabled only on endpoint-facing access ports, not trunks/uplinks.
- [ ] SSH works with local authentication and Telnet is disabled.
- [ ] Save the Packet Tracer project and sanitized configs to the repository.

## Evidence images

The currently documented SVG files are recreated from the visible details in the supplied screenshots. They are not pixel-identical uploads of the original images. See [`images/README.md`](images/README.md).
