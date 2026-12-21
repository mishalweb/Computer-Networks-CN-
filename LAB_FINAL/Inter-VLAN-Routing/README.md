# Inter-VLAN routing with Router-on-a-Stick

**AIUB · Computer Networks · Section G · Fall 2026–2027**

Six PCs share three VLANs across two Cisco 2960 switches. Router0 routes traffic between VLANs over one physical interface using IEEE 802.1Q tags.

[Open the Packet Tracer project](Inter-VLAN-Routing.pkt) · [Rebuild the configuration](configuration.txt)

![Router0 connects to Switch0, which connects to Switch1. Each switch serves three PCs.](screenshots/topology.png)

## Addressing and ports

Each network uses a /24 mask (255.255.255.0). Each row uses the same access port on both switches.

| VLAN | Access port | Switch0 host | Switch1 host | Router0 gateway |
|---|---|---|---|---|
| 10 · A | Fa0/2 | PC0 · 192.168.10.1 | PC3 · 192.168.10.2 | 192.168.10.254 |
| 20 · B | Fa0/3 | PC1 · 192.168.20.1 | PC4 · 192.168.20.2 | 192.168.20.254 |
| 30 · C | Fa0/4 | PC2 · 192.168.30.1 | PC5 · 192.168.30.2 | 192.168.30.254 |

Switch0 Fa0/1 connects to Router0 Fa0/0. Switch0 Fa0/5 connects to Switch1 Fa0/1. Both trunks carry VLANs 10, 20 and 30.

## Reproduce the tests

Download the project with GitHub's **Download raw file** button and open it in Cisco Packet Tracer. Wait for the links to turn green. On PC0, open **Desktop → Command Prompt** and run the commands below.

```text
ipconfig
ping 192.168.10.2
ping 192.168.20.1
ping 192.168.30.2
```

| From PC0 | What the test checks | Captured replies |
|---|---|---|
| PC3 | VLAN 10 across the switch trunk | 4/4 |
| PC1 | Routing from VLAN 10 to VLAN 20 | 4/4 |
| PC5 | Routing to VLAN 30 across both switches | 4/4 |

![PC0 ping results showing zero packet loss for all three destinations](screenshots/ping-test.png)

If every ping times out, check PC0's FastEthernet0 address first. If it shows 0.0.0.0, restore the static settings under **Desktop → IP Configuration**, test the gateway, then save the project.

## Device checks

<details>
<summary>Switch0 — access VLANs and both trunks</summary>

![Switch0 VLAN membership and forwarding trunks](screenshots/switch0.png)

</details>

<details>
<summary>Switch1 — access VLANs and uplink</summary>

![Switch1 VLAN membership and Fa0/1 trunk](screenshots/switch1.png)

</details>

<details>
<summary>Router0 — physical interface and three subinterfaces</summary>

![Router0 interface addresses and up/up status](screenshots/router0.png)

</details>
