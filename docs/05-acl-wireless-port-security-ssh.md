# Part 5 — ACL, wireless, port security, and SSH

This part records the latest screenshots. The screenshots are transcribed into SVG evidence files; they are not the original image binaries. No SSH screenshot/config output was provided, so the SSH section below is a recommended template, not a claim about the configuration already present in the Packet Tracer project.

## A. Extended ACL on `L3-CORE-SW`

The screenshot shows an extended named ACL called `GUEST-IN`, including a DHCP permit, deny entries, and a final permit. A second CLI screenshot also shows a standard ACL called `NAT` for NAT source selection; that NAT ACL is described in Part 04 and should not be confused with this extended ACL.

Visible ACL intent/content (cleaned for readability):

```text
ip access-list extended GUEST-IN
 remark ALLOW DHCP
 permit udp any eq bootpc any eq bootps
 remark BLOCK FORNET DESK
 deny ip any 192.168.10.0 0.0.0.255
 remark BLOCK MANAGEMENT
 deny ip any 192.168.20.0 0.0.0.255
 remark BLOCK HOTEL SERVICES
 deny ip any 192.168.99.0 0.0.0.255
 deny ip any 192.168.40.0 0.0.0.255
 remark BLOCK NETWORK MANAGEMENT
 deny ip any 192.168.99.0 0.0.0.255
 remark BLOCK CORE-EDGE TRANSIT
 deny ip any 10.0.0.0 0.0.0.3
 remark ALLOW INTERNET
 permit ip any any
```

> The ACL screenshot contains inconsistent/possibly mistyped remarks and repeats the VLAN 99 deny. It also denies the entire VLAN 10 and VLAN 20 destinations and the `10.0.0.0/30` core-edge transit network. The screenshot does not show the ACL being applied to an interface or SVI, nor its direction. Do not apply this ACL blindly: it may block required hotel traffic or routing. Decide the intended source VLAN and policy, use least privilege, attach the ACL on the appropriate interface/direction, then test both permitted and denied flows. The DHCP permit shown is `bootpc` to `bootps`; confirm DHCP replies/relay behavior in your topology.

Verification commands:

```text
show access-lists GUEST-IN
show ip interface
show running-config | include access-group
```

### Evidence: ACL CLI output

![ACL configuration transcription](../images/acl-guest-in.svg)

## B. Guest wireless configuration

The access-point screenshot shows:

- SSID: `Hotel-Guest`
- Radio/interface: Port 1 enabled
- 5 GHz channel: `112`
- Coverage range shown: `120.00` meters
- Authentication: WPA2-PSK
- Encryption: AES

The screenshot also exposes the WPA2 passphrase. It is intentionally not repeated here; change/rotate it before sharing the project publicly. In Packet Tracer, configure the AP SSID and WPA2-PSK/AES settings, then ensure the AP's wired switch port is assigned to the guest VLAN (VLAN 30) and clients receive `192.168.30.0/24` DHCP settings.

Verification:

1. Associate a test laptop with `Hotel-Guest` using the rotated passphrase.
2. Confirm its address is `192.168.30.x/24`, gateway `192.168.30.1`.
3. Test only the intended guest services and confirm restricted internal networks remain inaccessible.

### Evidence: access point settings

![Guest wireless configuration transcription; secret omitted](../images/wireless-guest.svg)

## C. Switch port security

The switch CLI screenshot shows port security configured on `SW-A` interface ranges `Fa0/2-3` and `Fa0/6-7` with one secure MAC address maximum, sticky learning, and violation mode `restrict`.

```text
configure terminal
interface range fastEthernet0/2-3
 switchport mode access
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 switchport port-security violation restrict
exit
interface range fastEthernet0/6-7
 switchport mode access
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 switchport port-security violation restrict
end
```

Apply only to endpoint-facing access ports. Do not apply these settings to inter-switch trunks or ports that legitimately connect multiple devices. Save the configuration after confirming learned MAC addresses.

Verification commands:

```text
show port-security
show port-security interface fastEthernet0/2
show port-security address
```

### Evidence: port-security commands

![Port-security configuration transcription](../images/port-security.svg)

## D. SSH management (recommended template)

No SSH setup screenshot or command output was supplied, so this is a secure example to configure on each Cisco switch/router that needs remote management. Replace the domain/user/password and management subnet with your project values. Use a strong unique secret; do not commit plaintext credentials.

```text
configure terminal
hostname L3-CORE-SW
ip domain-name hotel.local
username netadmin privilege 15 secret <use-a-strong-unique-secret>
crypto key generate rsa modulus 2048
ip ssh version 2
line vty 0 15
 login local
 transport input ssh
 exec-timeout 10 0
end
write memory
```

If the device supports only a smaller VTY range, use the available VTY lines. Ensure management access is reachable only from the management network, for example by applying a carefully tested standard ACL to the VTY lines:

```text
ip access-list standard SSH-MGMT
 permit 192.168.99.0 0.0.0.255
 deny any
line vty 0 15
 access-class SSH-MGMT in
```

Verify with:

```text
show ip ssh
show crypto key mypubkey rsa
show running-config | section line vty
```

Test SSH from an authorized management PC and verify Telnet is rejected. Packet Tracer device models may differ in supported RSA key sizes and VTY line ranges.

### Evidence: SSH

No SSH screenshot was included in the latest evidence. Add a screenshot showing successful SSH access and the sanitized VTY configuration when available.
