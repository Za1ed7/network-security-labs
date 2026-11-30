# Lab 13: Network Address Translation (NAT / PAT with ACL)

> **Academic Lab** (University Coursework — Computer Networks & Information Security)  
> **Source Lab:** `المختبر 13من الشبكات.docx`  
> **Source title:** `Лабораторная работа №12 — «Изучение технологии NAT»` (the DOCX header retains the previous lab number; this NAT report is Lab 13 based on its filename and contents)

## Objective

Study and configure Network Address Translation overload (PAT) using a standard access list (`access-list 1`) and a default route on Cisco 1841 `Router5`, to test connectivity from the internal LAN `192.168.1.0/24` toward external address `210.210.1.1`.

## Requirements

1. Build the multi-router, multi-switch Packet Tracer topology shown in the report: `Router5`, `Router6`, `Router7`; `Switch2`, `Switch3`; and `PC4`–`PC7`.
2. Configure static IPv4 addressing on `PC4` and configure the documented `Router5` interfaces, ACL, PAT overload, and default route.
3. Verify gateway and external-address reachability from `PC4` using `ping`.

## Environment

- **Simulator:** Cisco Packet Tracer (version not verified)
- **Devices shown:** 3 × Cisco 1841 routers (`Router5`, `Router6`, `Router7`); 2 × Cisco 2960-24TT switches (`Switch2`, `Switch3`); 4 × `PC-PT` hosts (`PC4`–`PC7`)
- **Topology file:** [lab-13-nat.pkt](topology/lab-13-nat.pkt)

### Verified Addressing and NAT Parameters

| Device/setting | Observed value |
|---|---|
| `PC4` — `FastEthernet0` | `192.168.1.2` / `255.255.255.0`; gateway `192.168.1.1`; DNS `0.0.0.0` |
| `Router5` — `FastEthernet0/1` (`ip nat inside`) | `192.168.1.1` / `255.255.255.0` |
| `Router5` — `FastEthernet0/0` (`ip nat outside`) | `210.210.1.2` / `255.255.255.252` |
| Standard ACL | `access-list 1 permit 192.168.1.0 0.0.0.255` |
| PAT overload | `ip nat inside source list 1 interface fastEthernet 0/0 overload` |
| `Router5` default route | `0.0.0.0 0.0.0.0` via `210.210.1.1` |

## Implementation

The report screenshots show the three-router/two-switch/four-host topology, static IPv4 settings on `PC4`, and `Router5` configuration. `Router5` marks `FastEthernet0/0` as outside and `FastEthernet0/1` as inside, applies ACL 1 to the inside subnet for PAT overload on the outside interface, adds a default route via `210.210.1.1`, and saves the configuration with `wr`. The screenshots then show `PC4` pinging its gateway and the external target.

## Commands & Configuration

### Router5 — Configuration Shown

```ios
en
configure terminal
interface fastEthernet 0/0
ip address 210.210.1.2 255.255.255.252
ip nat outside
no shutdown
exit
interface fastEthernet 0/1
ip address 192.168.1.1 255.255.255.0
ip nat inside
no shutdown
exit
access-list 1 permit 192.168.1.0 0.0.0.255
ip nat inside source list 1 interface fastEthernet 0/0 overload
ip route 0.0.0.0 0.0.0.0 210.210.1.1
end
wr
```

### PC4 — Connectivity Checks

```text
ping 192.168.1.1
ping 210.210.1.1
```

## Evidence

| Screenshot | Evidence |
|---|---|
| [image1.png](screenshots/image1.png) | Packet Tracer topology showing `Router5`–`Router7`, `Switch2`–`Switch3`, and `PC4`–`PC7` |
| [image2.png](screenshots/image2.png) | `PC4` static IPv4 configuration: `192.168.1.2/24`, gateway `192.168.1.1`, DNS `0.0.0.0` |
| [image3.png](screenshots/image3.png) | `Router5` interface, ACL 1, PAT overload, default-route, and save commands |
| [image4.png](screenshots/image4.png) | `PC4` ping results for `192.168.1.1` and `210.210.1.1` |
| Packet Tracer topology | [lab-13-nat.pkt](topology/lab-13-nat.pkt) |

All four extracted screenshots have distinct SHA-256 hashes. No personal or professor names were visible in the screenshots reviewed. The source DOCX is not included in this repository.

## Results & Security Observations

- **Gateway reachability:** `ping 192.168.1.1` received 4/4 replies (0% loss, TTL 255).
- **External target reachability:** The first `ping 210.210.1.1` received 3/4 replies (25% loss, TTL 254); the second received 4/4 replies (0% loss, TTL 254).
- **Evidence scope:** The report prose mentions checking `show ip nat translations`, but no such output is shown in the four screenshots. The screenshots also do not show separate configurations or tests for `PC5`–`PC7`, `Router6`, or `Router7`; this README does not claim those were verified.
- **Security observation:** PAT translates eligible inside source addresses behind the outside interface address, conserving external addresses. This configuration does not show a static inbound mapping. NAT/PAT is not a firewall: ACL 1 selects the `/24` sources for translation and does not provide granular protocol or destination filtering. Production networks should use explicit ingress/egress filtering and appropriate perimeter controls.

## Skills Demonstrated

- Configuring NAT overload (PAT) with a standard ACL
- Assigning inside and outside roles to router interfaces
- Configuring a static default route
- Verifying gateway and routed reachability with `ping` and interpreting TTL and packet loss
- Reviewing the scope of an ACL and the limits of NAT as a security control

## Notes

This is academic coursework and hands-on lab work, not professional work experience. The Packet Tracer version is not verified. The DOCX header's Lab 12 numbering is template carry-over; the source filename and NAT contents identify this work as Lab 13.
