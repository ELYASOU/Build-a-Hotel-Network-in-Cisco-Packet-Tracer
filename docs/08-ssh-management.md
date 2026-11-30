# Part 8 — SSH remote management

The supplied screenshot documents the SSH setup on the Layer 3 core switch, `L3-CORE-SW`. It shows a local privileged account, the `hotel.local` domain name, a 2048-bit RSA key pair, a standard ACL for management-source networks, and SSH-only VTY transport.

## Configuration

Use a locally chosen secret for the account. Do not copy passwords into documentation or commit them to Git.

```text
configure terminal
username netadmin privilege 15 secret <CHOOSE-A-STRONG-SECRET>
ip domain-name hotel.local
crypto key generate rsa
! When prompted for modulus size, enter:
2048

ip access-list standard SSH-MANAGEMENT
 permit 192.168.20.0 0.0.0.255
 permit 192.168.99.0 0.0.0.255
 deny any
exit

line vty 0 15
 login local
 transport input ssh
 access-class SSH-MANAGEMENT in
exit
end
```

The ACL allows SSH management connections from VLAN 20 (`192.168.20.0/24`) and VLAN 99 (`192.168.99.0/24`) and denies other source addresses. The VTY configuration uses the local username database and accepts SSH rather than Telnet.

## Important correction visible in the screenshot

The final command in the supplied capture is typed as `access-calss SSH-MANAGEMENT in` and the switch displays an invalid-input marker. The correct IOS command is:

```text
access-class SSH-MANAGEMENT in
```

Enter the corrected command from VTY line configuration mode and verify it was accepted. The screenshot alone does not prove that the VTY access-class command was successfully applied.

The screenshot also shows an initial invalid RSA command attempt, followed by successful generation after selecting a 2048-bit modulus. The corrected workflow above uses `crypto key generate rsa` and answers the modulus prompt with `2048`.

## Verification

```text
show ip ssh
show access-lists SSH-MANAGEMENT
show running-config
```

From a device in VLAN 20 or VLAN 99, test an SSH session to the core switch's management address. Then test from a source outside those networks and confirm that it is denied. Use the actual management IP and account secret configured in your Packet Tracer file.

### Evidence — SSH setup on L3-CORE-SW

![SSH management configuration](../images/evidence/ssh-management.png)

> The local user's secret is masked in the committed screenshot.
