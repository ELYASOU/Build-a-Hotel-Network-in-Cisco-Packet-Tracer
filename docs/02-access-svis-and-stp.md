# Access ports, SVIs, inter-VLAN routing, and STP root

## Access switch ports

The access ports on the four access switches are configured as access ports and assigned to the appropriate VLAN. Use the actual VLAN ID and interface for each hotel endpoint; these mappings are not visible in the screenshots yet.

Example IOS configuration:

```text
interface <interface-id>
 switchport mode access
 switchport access vlan <vlan-id>
```

Ensure the VLAN exists on the switch before assigning it. Uplinks between switches should remain trunks, not access ports.

## Layer 3 routing and SVI addresses

On `L3-CORE-SW`, `ip routing` enables Layer 3 routing. The `show ip interface brief` output shows these SVIs as up/up. The subnet mask provided for the VLANs is `255.255.255.0` (`/24`).

| VLAN | SVI gateway | Subnet | Usable host range | Broadcast |
|---:|---|---|---|---|
| 10 | `192.168.10.1/24` | `192.168.10.0/24` | `192.168.10.1`–`192.168.10.254` | `192.168.10.255` |
| 20 | `192.168.20.1/24` | `192.168.20.0/24` | `192.168.20.1`–`192.168.20.254` | `192.168.20.255` |
| 30 | `192.168.30.1/24` | `192.168.30.0/24` | `192.168.30.1`–`192.168.30.254` | `192.168.30.255` |
| 40 | `192.168.40.1/24` | `192.168.40.0/24` | `192.168.40.1`–`192.168.40.254` | `192.168.40.255` |
| 99 | `192.168.99.1/24` | `192.168.99.0/24` | `192.168.99.1`–`192.168.99.254` | `192.168.99.255` |

The observed SVI addresses are `192.168.10.1`, `192.168.20.1`, `192.168.30.1`, `192.168.40.1`, and `192.168.99.1`; each is shown up/up in the screenshot. The `/24` mask was supplied afterward and is documented here.

Example core configuration:

```text
ip routing
interface vlan 10
 ip address 192.168.10.1 255.255.255.0
 no shutdown
```

Repeat for VLANs 20, 30, 40, and 99 using their corresponding gateway addresses. An SVI generally comes up only when the VLAN exists and has at least one active Layer 2 port in that VLAN (or another qualifying active port/trunk).

## STP root primary

The core was configured to be the primary spanning-tree root for these VLANs:

```text
spanning-tree vlan 10,20,30,40,99,999 root primary
```

The provided `show spanning-tree` output confirms that `L3-CORE-SW` is the root for VLANs 10 and 20, and the visible portion also shows VLAN 30. The command includes VLANs 40, 99, and 999; their corresponding output is not visible in the supplied capture, so verify them on the switch.

## Verification

From configuration mode, use `do` to run show commands without leaving configuration mode. The screenshot shows `do show int brief` was rejected; the successful command was:

```text
do show ip interface brief
```

Other useful checks:

```text
show ip route
show spanning-tree vlan 10,20,30,40,99,999
show vlan brief
show interfaces trunk
```

Confirm the root bridge for every intended VLAN and ensure all access ports are assigned to the intended VLAN. The topology image below is a simplified recreation of the supplied screenshot, not the original Packet Tracer file.

![Core and access-switch topology (recreated)](../images/hotel-switch-topology.svg)

## Evidence images

- [SVI and interface status output (recreated)](../images/svi-interface-status.svg)
- [Spanning-tree output (recreated from the visible portion)](../images/stp-root-output.svg)
- [Simplified switch topology (recreated)](../images/hotel-switch-topology.svg)

These SVGs are text/diagram recreations from the user-provided screenshots, not the original screenshot files. Add the original screenshots and `.pkt` file when available.
