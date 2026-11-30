# Lab 12: OSPF Fault Tolerance and Reachability Testing

> **Academic Lab** (University Coursework — Computer Networks & Information Security)  
> **Source Lab:** `Лабораторная работа №12 — «Изучение отказоустойчивости протокола динамической маршрутизации OSPF»`

## Objective

Examine OSPF routing fault tolerance on a multi-router triangle topology in Cisco Packet Tracer and analyze reachability behavior under link/path testing.

## Requirements

1. Open or prepare the three-router (`Router0`, `Router1`, `Router2` — `Cisco 2911`) and three-host (`PC0`, `PC1`, `PC2`) triangle topology.
2. Verify device interface/IP settings, inspect the OSPF configuration, and check ICMP reachability across nodes.

## Environment

- **Simulator:** Cisco Packet Tracer (version not verified)
- **Devices:** 3 × `Cisco 2911` (`Router0`, `Router1`, `Router2`); 3 × `PC-PT` (`PC0`, `PC1`, `PC2`)
- **Topology file:** [lab-12-ospf-fault-tolerance.pkt](topology/lab-12-ospf-fault-tolerance.pkt)

### Observed Addressing and Interface Details

| Device/interface | Observed address and state |
|---|---|
| `Router0` — `GigabitEthernet0/0` | `10.10.10.1` / `255.255.255.252`; configured in the initial CLI screenshot |
| `PC0` — `FastEthernet0` | `192.168.1.2` / `255.255.255.0`; gateway `192.168.1.1`; DNS `0.0.0.0` |
| Router shown in `show ip interface brief` / running-config excerpts — `GigabitEthernet0/0` | `10.10.10.2/30`, `up/up` |
| Same router — `GigabitEthernet0/1` | `10.10.12.1/30`, `up/up` |
| Same router — `GigabitEthernet0/2` | `192.168.2.1/24`, `up/up` |
| Same router — `Loopback0` | `192.168.100.2/32`, `up/up` |
| Same router — `Vlan1` | Unassigned, administratively down/down |
| `PC2` — Command Prompt | `ping 192.168.1.2 -n 1000`; interrupted after 32 replies/probes, with 31 received, 1 lost (4% loss), TTL 125 |

## Implementation

The supplied report and screenshots show a three-router triangle with `PC0`–`PC2`, initial `Router0` `GigabitEthernet0/0` setup, and static IPv4 settings on `PC0`. The evidence also shows an interface-status check and a running-configuration excerpt containing `router ospf 1` and `log-adjacency-changes`. Reachability was checked with `ping 192.168.1.2` from `Router0` and with `ping 192.168.1.2 -n 1000` from `PC2`.

Screenshots 1–6 are the same setup/configuration/routing images embedded in Lab 11's report. They are retained here because the Lab 12 report embeds them as its setup and status evidence. The Lab 12-specific ping evidence is in screenshots 7 and 8.

## Commands & Configuration

### Router0 — Initial Interface Setup

```ios
en
configure terminal
interface g0/0
ip address 10.10.10.1 255.255.255.252
no shutdown
exit
```

### Router Verification and OSPF Excerpt

The screenshots show `show ip interface brief` and this running-configuration excerpt:

```ios
router ospf 1
 log-adjacency-changes
```

The captured OSPF excerpt does not show `network ... area 0` statements.

### Reachability Checks

```ios
ping 192.168.1.2
```

```text
ping 192.168.1.2 -n 1000
```

## Evidence

| Screenshot | Evidence |
|---|---|
| [image1.png](screenshots/image1.png) | Three-router triangle with `PC0`, `PC1`, and `PC2` |
| [image2.png](screenshots/image2.png) | Router0 interface setup |
| [image3.png](screenshots/image3.png) | PC0 IPv4 address, mask, and gateway |
| [image4.png](screenshots/image4.png) | Router interface status (`show ip interface brief`) |
| [image5.png](screenshots/image5.png) | OSPF configuration excerpt |
| [image6.png](screenshots/image6.png) | `show ip route` output with connected/local entries; no `O` routes are visible |
| [image7.png](screenshots/image7.png) | Router0 ping to `192.168.1.2`: first 4/5 (80%), then 5/5 (100%) |
| [image8.png](screenshots/image8.png) | PC2 ping to `192.168.1.2 -n 1000`, interrupted at 32 probes: 31 received, 1 lost (4%), TTL 125, RTT 0–30 ms, average 1 ms |
| Packet Tracer topology | [lab-12-ospf-fault-tolerance.pkt](topology/lab-12-ospf-fault-tolerance.pkt) |

The DOCX inserts the same `image8.png` twice, so the repeated placement is represented once here. The task text says screenshot 8 duplicates screenshot 7, but the actual embedded files have different SHA-256 hashes and different contents: image7 is the Router0 ping screenshot, and image8 is the PC2 probe. Both are retained to document the distinct captured results. All eight extracted image files have distinct SHA-256 hashes from one another. No personal or professor names were visible in the screenshots reviewed.

## Results & Security Observations

- **Router0 reachability:** The first ping to `192.168.1.2` received 4/5 replies (80%); the second received 5/5 (100%).
- **PC2 reachability:** The `-n 1000` ping was stopped after 32 probes. The displayed summary is 32 sent, 31 received, 1 lost (4% loss); TTL 125; minimum RTT 0 ms, maximum 30 ms, average 1 ms.
- **Evidence scope:** The report prose describes disabling a router link, route failover, `tracert`, and `show ip route` after failover. Those post-failover outputs are not shown in the retained screenshots. The visible `show ip route` output contains connected (`C`) and local (`L`) routes only; no OSPF (`O`) routes are shown. The captured OSPF excerpt contains `log-adjacency-changes` but no `network` statements. Therefore this README does not claim that failover, an alternate OSPF route, or zero packet loss was verified by the screenshots.
- **Security observation:** OSPF authentication and restricting OSPF hellos to transit links with `passive-interface` on edge/non-neighbor interfaces are production hardening measures; they were not configured or tested in this lab.

## Skills Demonstrated

- Reviewing a redundant multi-router topology and OSPF-related evidence
- Inspecting Cisco IOS interface and OSPF configuration excerpts
- Running ICMP reachability checks and interpreting packet loss and TTL
- Comparing report claims with captured network evidence
- Identifying control-plane hardening measures for further study

## Notes

This is academic coursework and hands-on lab material, not professional work experience. The Packet Tracer version is not verified. The source DOCX is not included in this repository.
