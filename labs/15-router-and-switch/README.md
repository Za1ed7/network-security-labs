# Lab 04: Simple Inter-Subnet Network with Router and Switch

> **Academic Lab** (University Coursework — Computer Networks & Information Security)  
> **Source Lab:** `Лабораторная работа №4 — «Построение простейшей компьютерной сети с использованием маршрутизатора и коммутатора»`

## Objective

Build and verify a basic routed network connecting two separate IPv4 subnets using a Layer 3 router and a Layer 2 switch in Cisco Packet Tracer.

## Requirements

1. Launch Cisco Packet Tracer and prepare the workspace (`Задание 1`).
2. Assemble a topology with `PC0`, `PC1`, a `Cisco 2960-24TT` switch (`Switch0`), and a `Cisco 1841` router (`Router0`); configure static IPv4 addressing on both hosts (`Задание 2`).
3. Configure `Router0` interfaces `FastEthernet0/0` and `FastEthernet0/1` through Cisco IOS CLI, enable them with `no shutdown`, and save the configuration with `write memory`.
4. Verify inter-subnet connectivity with `ping`, inspect router and switch interface states with `show ip interface brief`, and inspect the router ARP table with `show arp`.

## Environment

- **Simulator:** Cisco Packet Tracer (version not verified)
- **Devices:** Two `PC-PT` hosts (`PC0`, `PC1`), one `Cisco 2960-24TT` switch (`Switch0`), and one `Cisco 1841` router (`Router0`)
- **Router IOS:** `Cisco IOS Software, 1841 Software (C1841-ADVIPSERVICESK9-M), Version 12.4(15)T1, RELEASE SOFTWARE (fc2)`
- **Topology file:** [lab-04-router-and-switch.pkt](topology/lab-04-router-and-switch.pkt)

### Topology and Addressing

| Device | Interface | IPv4 address | Subnet mask | Default gateway | DNS | Connection |
|---|---|---|---|---|---|---|
| PC0 | FastEthernet0 | `192.168.1.3` | `255.255.255.0` | `192.168.1.1` | `0.0.0.0` | Switch0 |
| Router0 | FastEthernet0/0 | `192.168.1.1` | `255.255.255.0` | — | — | Switch0 |
| Router0 | FastEthernet0/1 | `192.168.0.1` | `255.255.255.0` | — | — | PC1 via crossover cable |
| PC1 | FastEthernet0 | `192.168.0.3` | `255.255.255.0` | `192.168.0.1` | `0.0.0.0` | Router0 via crossover cable |

## Implementation

The workspace was prepared and populated with the two PCs, switch, and router. `PC0` connects to `Switch0`, `Switch0` connects to `Router0`, and `Router0` connects directly to `PC1` using a crossover cable. The two hosts were assigned static IPv4 addresses and default gateways in separate `/24` subnets.

On `Router0`, `FastEthernet0/0` and `FastEthernet0/1` were assigned their respective gateway addresses and enabled with `no shutdown`. The configuration was saved with `write memory`. The report then verifies connectivity from `PC0`, router interface status, ARP entries, and switch interface status.

## Commands & Configuration

### Router0 Interface Configuration

```ios
enable
configure terminal
interface fastEthernet 0/0
ip address 192.168.1.1 255.255.255.0
no shutdown
exit
interface fastEthernet 0/1
ip address 192.168.0.1 255.255.255.0
no shutdown
exit
end
write memory
```

### Verification Commands

From `PC0`:

```text
ping 192.168.0.3
```

On `Router0`:

```ios
show ip interface brief
show arp
```

On `Switch0`:

```ios
enable
show ip interface brief
```

## Evidence

| Step | Evidence |
|---|---|
| 1 — Cisco Packet Tracer workspace | [image1.png](screenshots/image1.png) |
| 2.1 — Place PC0, Switch0, Router0, and PC1 | [image2.png](screenshots/image2.png) |
| 2.2 — Connected topology; links green, Router0–PC1 crossover cable | [image3.png](screenshots/image3.png) |
| 2.3 — PC0 static IPv4 configuration | [image4.png](screenshots/image4.png) |
| 2.4 — PC1 static IPv4 configuration | [image5.png](screenshots/image5.png) |
| 2.5 — Router0 interface configuration and `write memory` | [image6.png](screenshots/image6.png) |
| 3.1 — PC0 `ping 192.168.0.3` | [image7.png](screenshots/image7.png) |
| 3.2 — Router0 `show ip interface brief` | [image8.png](screenshots/image8.png) |
| 3.3 — Router0 `show arp` | [image9.png](screenshots/image9.png) |
| 4.1 — Switch0 `show ip interface brief` | [image10.png](screenshots/image10.png) |
| Packet Tracer topology | [lab-04-router-and-switch.pkt](topology/lab-04-router-and-switch.pkt) |

## Results & Observations

- **Inter-subnet connectivity:** The report shows three consecutive `ping 192.168.0.3` runs from `PC0`, each with `Sent = 4, Received = 4, Lost = 0 (0% loss)` and replies at `TTL=127`. The destination is in the other configured `/24` subnet, and the TTL shown is consistent with the traffic traversing the router.
- **Router interface status:** `show ip interface brief` shows `FastEthernet0/0` (`192.168.1.1`) and `FastEthernet0/1` (`192.168.0.1`) as `up/up`. `Vlan1` is `unassigned` and `administratively down/down`.
- **ARP resolution:** `show arp` displays these IP-to-MAC entries:

  | IP address | MAC address | Interface |
  |---|---|---|
  | `192.168.0.1` | `0002.4A42.0E02` | FastEthernet0/1 |
  | `192.168.0.3` | `0001.6387.9DB2` | FastEthernet0/1 |
  | `192.168.1.1` | `0002.4A42.0E01` | FastEthernet0/0 |
  | `192.168.1.3` | `0004.9AA4.91A5` | FastEthernet0/0 |

- **Switch port status:** The displayed `show ip interface brief` output shows `FastEthernet0/1` and `FastEthernet0/2` as `up/up`. The visible unused ports `FastEthernet0/3` through `FastEthernet0/21` are `down/down`, not administratively shut down. In production environments, unused switch ports are commonly disabled as a physical access hardening measure; that hardening was not performed in this lab.

## Skills Demonstrated

- Basic routed network design across two IPv4 subnets
- Cisco 1841 IOS interface configuration
- Static IPv4 addressing and default gateway configuration
- Inter-subnet ICMP connectivity verification
- Interface state and ARP table inspection
- Identifying unused switch ports as a hardening consideration

## Notes

This is an academic lab based on university coursework, not professional work experience. The screenshots and Packet Tracer topology are included as academic evidence. Review them for personal or university information before public release.