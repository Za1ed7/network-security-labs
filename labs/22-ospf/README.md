# Lab 11: Dynamic Routing with OSPF (Triangle Router Topology)

> **Academic Lab** (University Coursework — Computer Networks & Information Security)  
> **Source Lab:** `Лабораторная работа №11 — «Изучение процесса работы протокола динамической маршрутизации OSPF с использованием Cisco Packet Tracer»`

## Objective

Build a multi-router triangle network with three `Cisco 2911` routers (`Router0`, `Router1`, `Router2`) and three hosts (`PC0`, `PC1`, `PC2`) in Cisco Packet Tracer. Configure and inspect router interfaces and an OSPF process, then review interface and routing state and run ICMP reachability checks.

## Requirements

1. Assemble a triangle topology connecting `Router0`, `Router1`, and `Router2`, with end hosts `PC0`, `PC1`, and `PC2` (`Задание 1`).
2. Configure router interfaces, including GigabitEthernet and `Loopback0`, and host IPv4 addressing where shown.
3. Inspect the `router ospf 1` configuration and interface/routing state with `show ip interface brief` and `show ip route`.
4. Run the captured ICMP tests from `Router0` and `Router1`.

## Environment

- **Simulator:** Cisco Packet Tracer (version not verified)
- **Devices:** Three `Cisco 2911` routers (`Router0`, `Router1`, `Router2`) and three `PC-PT` hosts (`PC0`, `PC1`, `PC2`)
- **Topology file:** [lab-11-ospf.pkt](topology/lab-11-ospf.pkt)

### Observed Addressing and Interface Details

| Device/interface | Observed address and state |
|---|---|
| `Router0` — `GigabitEthernet0/0` | `10.10.10.1` / `255.255.255.252`; configured in the initial CLI screenshot |
| `PC0` — `FastEthernet0` | Static `192.168.1.2` / `255.255.255.0`; gateway `192.168.1.1`; DNS `0.0.0.0` |
| `Router1` — `GigabitEthernet0/0` | `10.10.10.2`; `up/up` |
| `Router1` — `GigabitEthernet0/1` | `10.10.12.1`; `up/up` |
| `Router1` — `GigabitEthernet0/2` | `192.168.2.1`; `up/up` |
| `Router1` — `Loopback0` | `192.168.100.2`; `up/up` |
| `Router1` — `Vlan1` | `unassigned`; administratively down/down |

## Implementation

The topology screenshot shows three 2911 routers in a triangle with one PC connected to each router. The Router0 CLI screenshot shows configuration of `GigabitEthernet0/0` as `10.10.10.1/30`; the PC0 configuration screenshot shows static address `192.168.1.2/24`, gateway `192.168.1.1`, and DNS `0.0.0.0`.

On `Router1`, `show ip interface brief` displays three up/up GigabitEthernet interfaces and an up/up loopback, with `Vlan1` administratively down/down. Its running-configuration excerpt includes `router ospf 1` and `log-adjacency-changes`. The captured excerpt does not show any OSPF `network ... area 0` statements. The `show ip route` output lists connected (`C`) and local (`L`) routes only; it does not display OSPF (`O`) routes.

The ping screenshots show differing reachability from the two routers. Router0 reaches `192.168.1.2` after an initial partial-success attempt; Router1 cannot reach that address but can reach `10.10.10.1`.

## Commands & Configuration

The following commands and configuration lines are visible in the screenshots.

### Router0 — Initial Interface Setup

```ios
en
configure terminal
interface g0/0
ip address 10.10.10.1 255.255.255.252
no shutdown
exit
```

The screenshot also shows an initial misspelled `interfase g0/0` attempt rejected by IOS before the corrected `interface g0/0` command.

### Router1 — Interface and OSPF Configuration Excerpts

`show ip interface brief` is visible, and the running-configuration excerpt contains:

```ios
router ospf 1
 log-adjacency-changes
```

The screenshot’s OSPF configuration excerpt does not show `network` statements.

### Router1 — Routing Table and Ping Checks

```ios
show ip route
ping 192.168.1.2
ping 10.10.10.1
```

### Router0 — Ping Check

```ios
ping 192.168.1.2
```

## Evidence

| Screenshot | Evidence |
|---|---|
| [image1.png](screenshots/image1.png) | Three-router triangle topology with PC0–PC2 |
| [image2.png](screenshots/image2.png) | Router0 `GigabitEthernet0/0` address and activation |
| [image3.png](screenshots/image3.png) | PC0 static IPv4 address, gateway, and DNS |
| [image4.png](screenshots/image4.png) | Router1 `show ip interface brief` output |
| [image5.png](screenshots/image5.png) | Router1 running-configuration excerpt, including `router ospf 1` and `log-adjacency-changes` |
| [image6.png](screenshots/image6.png) | Router1 `show ip route`, showing connected (`C`) and local (`L`) routes |
| [image7.png](screenshots/image7.png) | Router0 ping to `192.168.1.2`: first 4/5 replies, then 5/5 |
| [image8.png](screenshots/image8.png) | Router1 `show ip route` and pings to `192.168.1.2` and `10.10.10.1` |
| Packet Tracer topology | [lab-11-ospf.pkt](topology/lab-11-ospf.pkt) |

The DOCX embeds `image8.png` twice in the final evidence section. The repeated placement was omitted; `image8.png` is distinct from `image7.png` and is retained once because it contains Router1 evidence.

## Results & Security Observations

- **Router0 reachability:** The first ping from Router0 to `192.168.1.2` succeeded at `80%` (`4/5`); a second run succeeded at `100%` (`5/5`).
- **Router1 reachability:** A ping from Router1 to `192.168.1.2` succeeded at `0%` (`0/5`). A ping from Router1 to `10.10.10.1` succeeded at `100%` (`5/5`).
- **Routing-table evidence:** Router1’s `show ip route` lists directly connected and local prefixes, including `10.10.10.0/30`, `10.10.12.0/30`, `192.168.2.0/24`, and `192.168.100.2/32`. No `O` routes are visible, despite the report caption describing OSPF routes.
- **OSPF evidence scope:** The visible `router ospf 1` excerpt contains `log-adjacency-changes` but no `network ... area 0` statements. This README records the configuration and route output as captured and does not claim OSPF-learned routes or successful end-to-end OSPF convergence.
- **Security observation:** Routing protocols should be protected from untrusted peers. OSPF authentication and passive interfaces on segments without OSPF neighbors are production hardening options; they were not configured or tested in this lab. `Vlan1` is shown administratively down/down.

## Skills Demonstrated

- Multi-router triangle topology setup
- Cisco IOS interface and loopback addressing review
- OSPF process configuration inspection
- Interface and routing table auditing
- ICMP reachability troubleshooting across router links

## Notes

This is an academic lab based on university coursework, not professional work experience. The DOCX reuses the same embedded `image8.png` twice; that repeated occurrence is excluded from the README evidence list. The seven other screenshots plus this distinct Router1 screenshot provide eight unique image files in total. The screenshot captions claim OSPF network statements and OSPF routes, but those details are not visible in the corresponding configuration and routing output screenshots.