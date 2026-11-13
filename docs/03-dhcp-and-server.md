# Part 3 — DHCP, client test, and server setup

This part records the DHCP pools configured on `L3-CORE-SW`, the successful DHCP lease shown on a client, and the static IPv4 and web-service settings shown for the server.

## A. Configure DHCP pools on `L3-CORE-SW`

The screenshots show three DHCP pools for VLANs 10, 20, and 30. They use `/24` masks, the matching SVI as the default gateway, and DNS server `192.51.100.2`. The FRONT_DESK pool screenshot shows `192.168.30.1` through `192.168.30.20` excluded as well as `192.168.10.1` and `192.168.20.1`. Apply exclusions for addresses that must remain reserved in each subnet; the output does not clearly show a complete exclusion policy for every pool.

```text
configure terminal
ip dhcp excluded-address 192.168.10.1
ip dhcp excluded-address 192.168.20.1
ip dhcp excluded-address 192.168.30.1 192.168.30.20

ip dhcp pool FRONT_DESK
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
 dns-server 192.51.100.2
 domain-name hotel.local
exit

ip dhcp pool MANAGER_OFFICE
 network 192.168.20.0 255.255.255.0
 default-router 192.168.20.1
 dns-server 192.51.100.2
 domain-name hotel.local
exit

ip dhcp pool GUEST_WIFI
 network 192.168.30.0 255.255.255.0
 default-router 192.168.30.1
 dns-server 192.51.100.2
 domain-name hotel.local
exit
end
```

> The screenshots show `FRONT_DESK` for `192.168.10.0/24`, `MANAGER_OFFICE` for `192.168.20.0/24`, and `GUEST_WIFI` for `192.168.30.0/24`. The CLI capture has partial typing/overlapping lines; use the clean syntax above and verify the actual running configuration. Do not copy the intermediate `192.168.10.2` DNS entry that appears while commands are being typed; the later pool output and client lease show `192.51.100.2`.

### Evidence: DHCP pool configuration

The image below transcribes the visible pool names, subnet/gateway information, and DNS/domain settings from the CLI screenshot.

![DHCP pool configuration transcription](../images/dhcp-pool-config.svg)

## B. Verify a client receives DHCP settings

The client screenshot reports a successful DHCP request and shows a lease in the manager-office network:

| Setting | Value shown |
|---|---|
| IPv4 address | `192.168.20.2` |
| Subnet mask | `255.255.255.0` |
| Default gateway | `192.168.20.1` |
| DNS server | `192.51.100.2` |

On a Packet Tracer PC, open **Desktop → IP Configuration → DHCP**. Confirm that the request succeeds and the address, mask, gateway, and DNS match the intended VLAN. You can also verify from the switch with `show ip dhcp binding` and `show ip dhcp pool`.

```text
show ip dhcp binding
show ip dhcp pool
```

### Evidence: successful DHCP lease

![Client DHCP configuration showing 192.168.20.2](../images/dhcp-client-lease.svg)

## C. Configure a static address on the server

The server is shown with a static IPv4 configuration in VLAN 40. This is a static host address, not a DHCP reservation in the screenshots.

| Setting | Value shown |
|---|---|
| IPv4 address | `192.168.40.10` |
| Subnet mask | `255.255.255.0` |
| Default gateway | `192.168.40.1` |
| DNS server | `192.51.100.2` |

In Packet Tracer, open the server's **Desktop → IP Configuration**, select **Static**, and enter these values. Keep `192.168.40.10` outside any dynamic DHCP range for VLAN 40 if a pool is added there later.

### Evidence: static server IP configuration

![Server static IPv4 configuration](../images/server-static-ip.svg)

## D. Enable HTTP and HTTPS on the server

The server's **Services → HTTP** screen shows both HTTP and HTTPS set to **On**. In Packet Tracer, open **Services → HTTP**, select **On** for HTTP and HTTPS, and save/edit the website files as needed.

### Evidence: HTTP and HTTPS services enabled

![Server HTTP and HTTPS services enabled](../images/server-http-https.svg)

## E. Topology shown in the latest capture

The topology screenshot shows the core switch connected upstream to routers and downstream to access switches, with endpoints and a server attached. The accompanying drawing is a simplified recreation of the visible layout, not the original Packet Tracer project.

![Simplified hotel network topology](../images/hotel-network-topology.svg)

## Verification checklist

- [ ] `show ip dhcp pool` lists the expected pools and subnet sizes.
- [ ] `show ip dhcp binding` shows client leases.
- [ ] A client in VLAN 20 receives a `192.168.20.x/24` address, gateway `192.168.20.1`, and DNS `192.51.100.2`.
- [ ] The server uses static address `192.168.40.10/24`, gateway `192.168.40.1`, and DNS `192.51.100.2`.
- [ ] HTTP and HTTPS show **On** in the server's Services tab.
- [ ] Test reachability to the server and test the website from a client after confirming VLAN routing and DNS are configured.

The screenshots show HTTP/HTTPS enabled but do not show a browser test or DNS record, so successful web access/name resolution still needs to be tested and documented.
