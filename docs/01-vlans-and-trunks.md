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

## Commands used for verification

```text
show vlan brief
show interfaces trunk
show running-config
```

## Screenshot

The Packet Tracer screenshot from the conversation should be saved into the repository at:

`images/show-interface-trunk.png`

Once placed there, update this document with an image reference like:

```markdown
![show interface trunk](images/show-interface-trunk.png)
```

## Status

This stage documents the observed trunk setup from the screenshot provided. The actual image file should be uploaded into the `images/` folder to complete the evidence section.
