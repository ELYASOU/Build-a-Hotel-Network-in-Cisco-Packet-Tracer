# Part 1 — VLANs and switch trunks

This part documents the VLANs and trunk status observed on `L3-CORE-SW`.

## VLANs

Create the VLANs on the switches that need them. Replace the sample names with your final hotel department names if needed.

```text
configure terminal
vlan 10
 name VLAN10
vlan 20
 name VLAN20
vlan 30
 name VLAN30
vlan 40
 name VLAN40
vlan 99
 name MANAGEMENT
vlan 999
 name NATIVE
end
show vlan brief
```

## Trunk configuration

The screenshot shows three core ports trunking with native VLAN 999 and these allowed VLANs. Apply matching trunk settings at both ends of each link; confirm the connected switch and port before copying these examples.

```text
configure terminal
interface gigabitEthernet1/0/2
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 30,99,999
interface gigabitEthernet1/0/3
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,40,99,999
interface gigabitEthernet1/0/23
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 30,99,999
end
show interfaces trunk
```

### Evidence: trunk status

The image is a readable SVG transcription of the supplied `show int trunk` screenshot. All three ports show 802.1Q trunking and native VLAN 999.

![Trunk status output](../images/show-interface-trunk.svg)

| Port | Allowed VLANs | Native VLAN |
|---|---|---:|
| `Gi1/0/2` | 30, 99, 999 | 999 |
| `Gi1/0/3` | 10, 20, 40, 99, 999 | 999 |
| `Gi1/0/23` | 30, 99, 999 | 999 |

Use `show interfaces trunk` to verify allowed VLANs, active VLANs, and spanning-tree forwarding state. Configure only VLANs needed across each trunk. The exact VLAN descriptions and remote link endpoints remain to be confirmed.
