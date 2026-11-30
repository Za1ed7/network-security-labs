# Lab 15: Virtual Local Networks (VLANs & Inter-VLAN Routing)

> **Academic Lab** (University Coursework — Computer Networks & Information Security)  
> **Source Lab:** Lab 15, `المختبر الرابع عشر.docx`  
> **Source title:** `Лабораторная работа №14 — «Виртуальные локальные сети»` (the document header retains Lab 14 numbering)

## Objective

Study VLAN segmentation, access-port assignment, and inter-VLAN routing in Cisco Packet Tracer.

## Requirements

1. Build the multi-switch (`Cisco 2960-24TT`) and router (`Cisco 2811`) VLAN topology shown in the report, with end hosts.
2. Configure VLAN access ports and router subinterfaces using IEEE 802.1Q encapsulation for inter-VLAN packet forwarding.
3. Inspect VLAN port assignments with `show vlan brief` and check cross-VLAN reachability using `ping`.

## Environment

- **Simulator:** Cisco Packet Tracer (version not verified)
- **Devices shown:** One `Cisco 2811` router, four `Cisco 2960-24TT` switches (including `Switch1`), and multiple `PC-PT` hosts (including `PC3` and `PC13`)
- No Packet Tracer topology file is included; this task specifies not to duplicate an existing `.pkt` file.

### Observed Subinterfaces, VLANs, and Ping Targets

| Item | Observed configuration or result |
|---|---|
| Router `fa0/0` | `no shutdown` |
| Router `fa0/0.2` | `encapsulation dot1Q 2`; `192.168.2.1/24` |
| Router `fa0/0.3` | `encapsulation dot1Q 3`; `192.168.3.1/24` |
| Router `fa0/0.4` | `encapsulation dot1Q 4`; `172.16.4.1/16` |
| Router `fa0/0.5` | Interface command entered; no further configuration is visible |
| `Switch1` VLAN 1 (`default`) | Active; ports `Fa0/4`–`Fa0/22`, `Gig0/1`–`Gig0/2` |
| `Switch1` VLAN 2 (`VLAN2`) | Active; `Fa0/1`, `Fa0/2` |
| `Switch1` VLAN 3 (`VLAN3`) | Active; `Fa0/3` |
| `Switch1` VLAN 4 (`VLAN4`) | Active; no ports listed |
| `Switch1` VLAN 5 (`VLAN5`) | Active; no ports listed |
| `PC13` | `ping 172.17.5.10`: 4/4 replies, 0% loss, TTL 127; RTT 0–79 ms, average 25 ms |
| `PC3` | `ping 192.168.3.10`: 4/4 replies, 0% loss, TTL 127; RTT 1–77 ms, average 24 ms |

## Implementation

The screenshots document a topology with a router, four switches, and hosts grouped under VLAN 2 through VLAN 5. The router CLI shows `fa0/0` enabled and 802.1Q subinterfaces for VLANs 2, 3, and 4, followed by entry into `fa0/0.5` without further visible configuration. On `Switch1`, `Fa0/1`–`Fa0/2` are assigned to VLAN 2 and `Fa0/3` to VLAN 3; the configuration is saved with `write`, then checked with `show vlan brief`. The report also includes reachability tests from `PC13` and `PC3`.

## Commands & Configuration

### Router Subinterfaces

```ios
en
configure terminal
interface fa0/0
no shutdown
exit
interface fa0/0.2
encapsulation dot1Q 2
ip address 192.168.2.1 255.255.255.0
exit
interface fa0/0.3
encapsulation dot1Q 3
ip address 192.168.3.1 255.255.255.0
exit
interface fa0/0.4
encapsulation dot1Q 4
ip address 172.16.4.1 255.255.0.0
exit
interface fa0/0.5
```

The screenshot ends after entering `interface fa0/0.5`; no subsequent configuration is shown.

### Switch1 Access Ports and VLAN Verification

```ios
en
configure terminal
interface range fa0/1 - 2
switchport mode access
switchport access vlan 2
exit
interface fa0/3
switchport mode access
switchport access vlan 3
exit
end
write
show vlan brief
```

### Host Connectivity Checks

```text
PC13> ping 172.17.5.10
PC3> ping 192.168.3.10
```

## Evidence

| Screenshot | Evidence |
|---|---|
| [image1.png](screenshots/image1.png) | Topology diagram with VLAN 2, VLAN 3, VLAN 4, and VLAN 5 groups |
| [image2.png](screenshots/image2.png) | Router `fa0/0` and `fa0/0.2`–`fa0/0.5` CLI entries |
| [image3.png](screenshots/image3.png) | `Switch1` access-port configuration and `write` |
| [image4.png](screenshots/image4.png) | `Switch1` `show vlan brief` output |
| [image5.png](screenshots/image5.png) | `PC13` ping to `172.17.5.10` |
| [image6.png](screenshots/image6.png) | `PC3` ping to `192.168.3.10` |

All six extracted screenshots have distinct SHA-256 hashes. No personal or professor names were visible in the screenshots reviewed. The source DOCX is not included in this repository.

## Results & Security Observations

- **PC13 reachability:** `ping 172.17.5.10` received 4/4 replies (0% loss, TTL 127; RTT 0–79 ms, average 25 ms).
- **PC3 reachability:** `ping 192.168.3.10` received 4/4 replies (0% loss, TTL 127; RTT 1–77 ms, average 24 ms).
- **Evidence scope:** The assignment text mentions VLAN 6, but the topology diagram labels VLANs 2–5. `Switch1` shows assigned access ports only for VLAN 2 (`Fa0/1`, `Fa0/2`) and VLAN 3 (`Fa0/3`); VLAN 4 and VLAN 5 have no ports listed on this switch. The screenshots do not establish that all VLANs were configured or that VLAN 6 was implemented.
- **Security observation:** VLANs separate broadcast domains, while inter-VLAN routing permits communication between them. The shown VLAN 1 ports remain active in the default VLAN; their actual use is not established by this evidence. In production, disable or reassign unused ports and apply ACLs to enforce least-privilege traffic between VLANs. No ACL configuration is shown in this lab.

## Skills Demonstrated

- Reviewing VLAN topology and logical segmentation
- Assigning switch access ports to VLANs
- Configuring 802.1Q router subinterfaces
- Inspecting VLAN membership with `show vlan brief`
- Testing cross-VLAN reachability and interpreting TTL and ping statistics

## Notes

This is academic coursework and hands-on lab work, not professional work experience. The Packet Tracer version is not verified. The source DOCX is identified as Lab 15 for this portfolio entry; its internal heading still shows Lab 14. The six screenshots are the same image files already documented under Lab 14.
