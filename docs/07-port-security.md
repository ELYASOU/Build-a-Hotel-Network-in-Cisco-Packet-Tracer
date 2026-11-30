# Part 7 — Switch port security

The supplied CLI screenshot shows port security configured on switch **SW-A** for two groups of Fast Ethernet access ports:

- `FastEthernet0/2` through `FastEthernet0/3`
- `FastEthernet0/6` through `FastEthernet0/7`

Each port is configured to learn and retain a single secure MAC address using sticky learning. A violation uses **restrict** mode.

## Configuration

Apply the same policy to both interface ranges:

```text
configure terminal
interface range fastEthernet0/2-3
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 switchport port-security violation restrict
exit

interface range fastEthernet0/6-7
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 switchport port-security violation restrict
exit
end
```

The screenshot does not show the switchport access-mode commands. Confirm that these are endpoint-facing access ports and that the port VLAN assignments are correct before applying port security.

## What the settings do

| Command | Effect |
|---|---|
| `switchport port-security` | Enables port security on the interface. |
| `maximum 1` | Allows one secure MAC address per port. |
| `mac-address sticky` | Learns the connected device's MAC address dynamically and adds it to the secure-address configuration. |
| `violation restrict` | Drops frames from an unauthorized MAC address and records the violation without putting the port into the shutdown state. |

## Verification

```text
show port-security
show port-security interface fastEthernet0/2
show port-security address
show running-config
```

Test with the authorized endpoint first. A different device connected to a secured port should trigger the configured violation behavior. Be careful when moving devices: sticky MAC entries may need to be cleared or updated through the switch configuration.

### Evidence — SW-A port security

![Port security configuration on SW-A](../images/evidence/switch-port-security.png)
