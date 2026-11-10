# Part 2 — Access ports, SVIs, inter-VLAN routing, and STP

Each part below has its configuration commands followed by the corresponding evidence image or verification notes.

## A. Configure access ports on the four access switches

Assign each endpoint-facing access port to its intended VLAN. The screenshots do not identify the exact port-to-department mapping, so replace the example interface and VLAN ID with the actual values. Use a VLAN ID (not the descriptive VLAN name) in the usual `switchport access vlan` command.

```text
configure terminal
interface <access-port>
 switchport mode access
 switchport access vlan <vlan-id>
end
show vlan brief
```

Repeat on the access switches for each required access port. Do not configure switch-to-switch uplinks as access ports; those links should use the trunk settings from Part 1.

### Evidence: access-switch topology

This diagram is a simplified recreation of the visible topology screenshot. It identifies the core and the two access switches visible in that capture; it does not represent every device or all four access switches.

![Visible core and access switches](../images/hotel-switch-topology.svg)

## B. Enable Layer 3 routing and configure SVI gateways

The `show ip interface brief` screenshot shows SVIs 10, 20, 30, 40, and 99 up/up. You provided the `/24` mask (`255.255.255.0`). Configure the core as follows:

```text
configure terminal
ip routing
interface vlan 10
 ip address 192.168.10.1 255.255.255.0
 no shutdown
interface vlan 20
 ip address 192.168.20.1 255.255.255.0
 no shutdown
interface vlan 30
 ip address 192.168.30.1 255.255.255.0
 no shutdown
interface vlan 40
 ip address 192.168.40.1 255.255.255.0
 no shutdown
interface vlan 99
 ip address 192.168.99.1 255.255.255.0
 no shutdown
end
show ip interface brief
show ip route
```

### Evidence: SVI addresses and interface states

The screenshot shows the five gateway addresses below as up/up. VLAN 1 is unassigned and administratively down/down. The image is a readable transcription of the supplied output, not the original screenshot file.

![SVI address and interface status output](../images/svi-interface-status.svg)

| VLAN | Gateway | Subnet |
|---:|---|---|
| 10 | `192.168.10.1` | `192.168.10.0/24` |
| 20 | `192.168.20.1` | `192.168.20.0/24` |
| 30 | `192.168.30.1` | `192.168.30.0/24` |
| 40 | `192.168.40.1` | `192.168.40.0/24` |
| 99 | `192.168.99.1` | `192.168.99.0/24` |

A VLAN SVI typically becomes operational when its VLAN exists and has an active Layer 2 port (including a trunk carrying that VLAN). Confirm this in Packet Tracer if an SVI remains down.

## C. Make `L3-CORE-SW` the STP root

The command you used sets the core switch as primary root for the listed VLANs:

```text
configure terminal
spanning-tree vlan 10,20,30,40,99,999 root primary
end
show spanning-tree vlan 10
show spanning-tree vlan 20
show spanning-tree vlan 30
show spanning-tree vlan 40
show spanning-tree vlan 99
show spanning-tree vlan 999
```

### Evidence: spanning-tree output

The supplied screenshot visibly confirms `L3-CORE-SW` is root for VLANs 10 and 20, and the visible portion begins VLAN 30 and shows the same root address. It does not show the complete output for VLANs 30, 40, 99, or 999, so run the verification commands above to confirm every VLAN.

![Visible spanning-tree root output](../images/stp-root-output.svg)

## Command-line note

The screenshot shows `do show int brief` returned an invalid-input error. The successful command shown was `do show ip interface brief` (when remaining in configuration mode), or exit to privileged EXEC mode and run `show ip interface brief`.
