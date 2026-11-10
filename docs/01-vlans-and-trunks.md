# VLANs and switch trunking

## Project progress

This is the first implementation stage of the hotel network: create the VLANs, reserve a native VLAN, and configure the inter-switch links as 802.1Q trunks.

## VLAN plan shown so far

| VLAN ID | Purpose | Notes |
|---:|---|---|
| 10 | Guest/department VLAN | Present on the trunk from `Gi1/0/3` |
| 20 | Guest/department VLAN | Present on the trunk from `Gi1/0/3` |
| 30 | Guest/department VLAN | Present on `Gi1/0/2` and `Gi1/0/23` |
| 40 | Guest/department VLAN | Present on the trunk from `Gi1/0/3` |
| 99 | Management VLAN | Present on `Gi1/0/3` and `Gi1/0/23` |
| 999 | Native VLAN | Configured as the native VLAN on all three shown trunks |

> Confirm the exact hotel department mapping later and update this table with the real names and purpose of each VLAN.

## Trunk verification

On `L3-CORE-SW`, the command `show interface trunk` reported:

| Port | Mode | Encapsulation | Status | Native VLAN | Allowed VLANs |
|---|---|---|---|---:|---|
| `Gi1/0/2` | on | 802.1Q | trunking | 999 | 30, 99, 999 |
| `Gi1/0/3` | on | 802.1Q | trunking | 999 | 10, 20, 40, 99, 999 |
| `Gi1/0/23` | on | 802.1Q | trunking | 999 | 30, 99, 999 |

The screenshot also showed that all listed allowed VLANs were active in the management domain and in spanning-tree forwarding state (not pruned) on their respective trunks.

## Screenshot evidence

This screenshot was added to the repository and saved as an SVG recreation based on the Packet Tracer output:

![show interface trunk](../images/show-interface-trunk.svg)

## Commands used for verification

```text
show vlan brief
show interfaces trunk
show running-config
```

## Status

This stage documents the observed trunk setup from the screenshot provided. The evidence file is now stored in the repository under `images/show-interface-trunk.svg`.
