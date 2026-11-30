# Part 6 — Guest wireless configuration

The supplied Packet Tracer access-point screenshot shows the guest wireless profile configured on **Port 1**.

## Settings visible in the screenshot

| Setting | Value |
|---|---|
| Interface | Port 1 |
| Port status | On |
| SSID | `Hotel-Guest` |
| 5 GHz channel | `112` |
| Coverage range | `120` meters |
| Authentication | WPA2-PSK |
| Encryption | AES |
| Passphrase | Redacted in the repository image |

The topology places the guest access points on the guest network, VLAN 30 (`192.168.30.0/24`). The wireless screenshot shows the SSID and radio/security settings; it does not show the AP's switchport VLAN configuration or a successful client association.

## Configuration procedure

In Packet Tracer:

1. Open the access point and select **Config**.
2. Select **Port 1** and make sure the port is enabled.
3. Set the SSID to `Hotel-Guest`.
4. Set the 5 GHz channel to `112` and the coverage range to `120` meters as shown.
5. Select **WPA2-PSK** authentication and **AES** encryption.
6. Enter a strong, unique passphrase locally. The actual passphrase is intentionally not stored in this repository.

Make sure the AP's wired switch port is assigned to the intended guest VLAN, and check the VLAN/trunk path back to the Layer 3 core. The AP and client addressing should match the guest subnet.

## Verification

- Confirm the SSID is visible to a wireless client.
- Join using the locally configured passphrase.
- Confirm the client receives a `192.168.30.0/24` address, gateway `192.168.30.1`, and DNS server `192.51.100.2` if using the documented guest DHCP pool.
- Test the guest ACL restrictions described in [Part 5](05-guest-acl.md).

### Evidence — Hotel-Guest access point settings

![Guest wireless configuration in Packet Tracer](../images/evidence/guest-wireless.webp)

> The passphrase field is masked in the committed screenshot to avoid publishing a credential.
