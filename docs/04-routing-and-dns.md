# Part 4 — External routing and DNS

This part documents static routing from the hotel core to the edge router, NAT configuration on the edge router, and the DNS A record for the hotel website.

## A. Configure the edge-facing core link

The screenshot shows `L3-CORE-SW` with an interface address of `10.0.0.2/30` on `GigabitEthernet1/0/1`.

```text
configure terminal
interface gigabitEthernet1/0/1
 ip address 10.0.0.2 255.255.255.252
 no shutdown
exit

ip route 0.0.0.0 0.0.0.0 10.0.0.1
end
```

The command also points to the edge router as the default gateway. Verify the connected route and the default route:

```text
show ip interface brief
show ip route
```

### Evidence: core route configuration

The following image is a readable transcription of the supplied CLI output. The original `ip address` command contains an apparent caret error in the screenshot; the exact complete command intended from the surrounding configuration is `ip address 10.0.0.2 255.255.255.252`.

![Core static routing configuration](../images/core-edge-routing.svg)

## B. Configure the edge router

`EDGE-R1` has the same `/30` link network on `GigabitEthernet0/0` and a route to the hotel internal networks. The address `203.0.113.2/30` is on `GigabitEthernet0/0` in the latest screenshot.

```text
configure terminal
interface gigabitEthernet0/0
 ip address 203.0.113.2 255.255.255.252
 no shutdown

interface gigabitEthernet0/1
 ip address 10.0.0.1 255.255.255.252
 no shutdown

ip route 192.168.10.0 255.255.255.0 10.0.0.2
ip route 192.168.20.0 255.255.255.0 10.0.0.2
ip route 192.168.30.0 255.255.255.0 10.0.0.2
ip route 192.168.40.0 255.255.255.0 10.0.0.2
ip route 192.168.99.0 255.255.255.0 10.0.0.2
ip route 192.51.100.0 255.255.255.0 203.0.113.2
exit

ip access-list standard NAT
 permit 192.168.10.0 0.0.0.255
 permit 192.168.20.0 0.0.0.255
 permit 192.168.30.0 0.0.0.255
 permit 192.168.40.0 0.0.0.255
 permit 192.168.99.0 0.0.0.255
exit

ip nat inside source list NAT interface gigabitEthernet0/0 overload
interface gigabitEthernet0/1
 ip nat inside
interface gigabitEthernet0/0
 ip nat outside
exit
end
```

> The screenshot has possible interface/route ordering differences. Assign the addresses according to the topology links, verify cables and interface names, then use `show ip interface brief` and `show running-config` to confirm the final configuration.

### Evidence: edge-router static routes and NAT

This part should be documented beside the `EDGE-R1` CLI screenshot. The supplied output visibly includes static routes and a standard ACL used for NAT; complete NAT and interface commands must match the topology.

![Edge router configuration transcription](../images/edge-router-routing.svg)

## C. Configure a DNS A record

The DNS server at `192.51.100.2` has a DNS resource record for:

| Setting | Value |
|---|---|
| Name | `www.hoteltest.com` |
| Record type | A Record |
| Address | `198.51.100.2` |

In Packet Tracer, open the DNS server:

1. Select **Services**.
2. Select **DNS**.
3. Enable DNS.
4. Enter `www.hoteltest.com` as the name.
5. Enter `198.51.100.2` as the address.
6. Select **A Record**.
7. Click **Add**.

Then save the record and test name resolution from a PC configured with DNS `192.51.100.2`.

### Evidence: DNS A-record configuration

![DNS server A-record configuration](../images/dns-a-record.svg)

## D. Verification

Run these commands on `L3-CORE-SW` and `EDGE-R1`:

```text
show ip interface brief
show ip route
show access-lists
show ip nat translations
show ip nat statistics
ping 192.51.100.2
```

Test from a DHCP client:

- Ping `192.168.40.10` to test inter-VLAN routing.
- Ping `192.51.100.2` to test external/DNS reachability.
- Open `www.hoteltest.com` in a browser after confirming the DNS A record.
- Verify HTTP and HTTPS to the server where applicable.

## E. Latest topology screenshot

The topology screenshot shows the edge router, core/distribution device, access switches, server, PCs, printer, and wireless endpoints. Use the recreated topology below only as a layout reference; the `.pkt` file remains the authoritative project source.

![Hotel network topology with external routing](../images/hotel-network-topology.svg)
