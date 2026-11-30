# Part 5 — Guest network access control list (ACL)

The supplied CLI screenshot shows an extended ACL named `GUEST-IN` on `L3-CORE-SW`. Its intended purpose is to let guest clients use DHCP, block access to internal hotel networks and the core-edge transit subnet, and permit other destinations such as the internet.

## ACL rules

The screenshot contains repeated deny entries for VLAN 40 and VLAN 99. The cleaned configuration below removes those duplicate entries and makes the remarks easier to read; the permit and deny logic is preserved.

```text
configure terminal
ip access-list extended GUEST-IN
 remark Allow DHCP client requests
 permit udp any eq bootpc any eq bootps
 remark Block reception network
 deny ip any 192.168.10.0 0.0.0.255
 remark Block manager network
 deny ip any 192.168.20.0 0.0.0.255
 remark Block hotel server network
 deny ip any 192.168.40.0 0.0.0.255
 remark Block network management
 deny ip any 192.168.99.0 0.0.0.255
 remark Block core-edge transit network
 deny ip any 10.0.0.0 0.0.0.3
 remark Permit remaining destinations
 permit ip any any
exit
end
```

### Rule summary

| Rule | Purpose |
|---|---|
| DHCP permit | Allows client DHCP traffic from UDP bootpc to bootps. |
| Deny `192.168.10.0/24` | Blocks access to the reception network. |
| Deny `192.168.20.0/24` | Blocks access to the manager network. |
| Deny `192.168.40.0/24` | Blocks access to the hotel server network. |
| Deny `192.168.99.0/24` | Blocks access to the management network. |
| Deny `10.0.0.0/30` | Blocks access to the core-edge transit subnet. |
| Permit remaining IP | Allows traffic not matched by the previous rules, including potential internet-bound traffic. |

## Attach and verify the ACL

The supplied screenshot proves that the ACL was created, but it does **not** show the interface where it was applied. To enforce it for guest clients, confirm the correct Layer 3 guest interface and then apply the ACL inbound on the guest VLAN SVI if that matches the final design:

```text
configure terminal
interface vlan 30
 ip access-group GUEST-IN in
end
```

Do not apply this blindly if the ACL is already attached elsewhere. Check the running configuration and interface first:

```text
show access-lists GUEST-IN
show ip interface vlan 30
show running-config
```

Then test from a guest client: DHCP should still work; access to VLANs 10, 20, 40, and 99 should be denied; permitted internet access should depend on the routing and NAT configuration.

### Evidence — guest ACL on the Layer 3 core switch

![Guest ACL configuration](../images/evidence/guest-acl.png)

> The image preserves the captured command output. The written configuration above removes duplicate deny statements and normalizes remark text.
