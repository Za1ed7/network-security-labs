# Lab 05: VLAN Configuration and Access Ports (Part 1)

> **Academic Lab** (University Coursework — Computer Networks & Information Security)  
> **Source Lab:** `Лабораторная работа №5 — «Изучение технологии виртуальных локальных сетей VLAN»`

## Objective

Study and practice configuring Virtual Local Area Networks (VLANs) and switch access ports in Cisco Packet Tracer to segment a physical switch into logical networks.

## Requirements

1. Launch Cisco Packet Tracer and inspect the workspace (`Задание 1`).
2. Build a four-host topology (`PC0`–`PC3`) connected to a `Cisco 2960-24TT` switch (`Switch0`), visually grouped into two logical segments (`Задание 2`).
3. Create VLAN 2 (`professors`) and VLAN 3 (`students`) on `Switch0`, and assign access ports: `Fa0/1` and `Fa0/2` to VLAN 2; `Fa0/3` and `Fa0/4` to VLAN 3.
4. Verify VLANs and port membership with `show vlan` / `show vlan brief`, and test intra-VLAN connectivity with `ping`.

## Environment

- **Simulator:** Cisco Packet Tracer (version not verified)
- **Devices:** Four `PC-PT` hosts (`PC0`–`PC3`) and one `Cisco 2960-24TT` switch (`Switch0`)
- **Topology file:** [lab-05-vlan-part-1.pkt](topology/lab-05-vlan-part-1.pkt)

### Verified VLAN and Port Segmentation

| VLAN | Name | Status | Access ports | Hosts shown in topology | Connectivity evidence |
|---|---|---|---|---|---|
| 2 | `professors` | Active | `Fa0/1`, `Fa0/2` | `PC0`, `PC2` | `PC0` pinged `192.168.2.2` successfully |
| 3 | `students` | Active | `Fa0/3`, `Fa0/4` | `PC1`, `PC3` | `PC1` pinged `192.168.3.2` successfully after an initial timeout |
| 1 | `default` | Active | `Fa0/5`–`Fa0/24`, `Gig0/1`, `Gig0/2` | Unused ports shown in the switch output | Remained in the default VLAN in the captured output |

The report does not show static host IP configuration screens. Therefore this README records the verified ping targets but does not assign those addresses to specific hosts beyond the report’s explicit target descriptions.

## Implementation

Four PCs were placed and connected to `Switch0`; the workspace visually groups `PC0` with `PC2` and `PC1` with `PC3`. The switch CLI screenshot shows the creation of VLAN 2 named `professors`. An initial `vlan2` command was rejected; the corrected `vlan 2` command succeeded.

The `show vlan` and `show vlan brief` outputs show VLAN 2 (`professors`) with `Fa0/1` and `Fa0/2`, and VLAN 3 (`students`) with `Fa0/3` and `Fa0/4`. The report describes the VLAN 3 creation and port assignments, but the corresponding CLI configuration commands are not visible in the screenshots and are not reproduced below.

Connectivity was tested within each group: `PC0` pinged `192.168.2.2`, and `PC1` pinged `192.168.3.2`. The second ping test first timed out and then succeeded.

## Commands & Verification

Only commands visible in the evidence are listed here.

### Switch0 CLI

```ios
enable
configure terminal
vlan 2
name professors
exit
```

### Switch0 Verification

```ios
show vlan
show vlan brief
```

The VLAN 3 creation and the VLAN 2/VLAN 3 access-port membership are documented by the `show vlan` and `show vlan brief` output screenshots. Their configuration commands are not shown in the captured CLI evidence.

### Host Connectivity Checks

From `PC0`:

```text
ping 192.168.2.2
```

From `PC1`:

```text
ping 192.168.3.2
```

## Evidence

| Step | Evidence |
|---|---|
| 1 — Cisco Packet Tracer workspace | [image1.png](screenshots/image1.png) |
| 2.1 — Two-segment topology with PC0–PC3 and Switch0 | [image2.png](screenshots/image2.png) |
| 2.2 — Switch0 CLI creates VLAN 2 (`professors`) | [image3.png](screenshots/image3.png) |
| 2.3 — `show vlan` output lists VLAN 2 ports | [image4.png](screenshots/image4.png) |
| 2.4 — `show vlan brief` output for VLAN 2 | [image5.png](screenshots/image5.png) |
| 2.5 — `show vlan brief` output for VLAN 2 and VLAN 3 port membership | [image6.png](screenshots/image6.png) |
| 2.6 — PC0 ping to `192.168.2.2` | [image7.png](screenshots/image7.png) |
| 2.7 — PC1 ping to `192.168.3.2`; first attempt times out, second succeeds | [image8.png](screenshots/image8.png) |
| Packet Tracer topology | [lab-05-vlan-part-1.pkt](topology/lab-05-vlan-part-1.pkt) |

## Results & Security Observations

- **VLAN membership:** `show vlan brief` shows active VLAN 2 (`professors`) with `Fa0/1`–`Fa0/2` and active VLAN 3 (`students`) with `Fa0/3`–`Fa0/4`.
- **Intra-VLAN connectivity:** `PC0` received four replies from `192.168.2.2` (`0% loss`, `TTL=128`). For `PC1` to `192.168.3.2`, the first attempt timed out; the next attempt received four replies (`0% loss`, `TTL=128`).
- **Default VLAN ports:** The captured output leaves `Fa0/5`–`Fa0/24`, `Gig0/1`, and `Gig0/2` in active VLAN 1 (`default`). In production hardening, unused switch ports should be administratively disabled and assigned to a dedicated unused VLAN; that change is not shown as performed in this lab.
- VLANs create separate Layer 2 broadcast domains. Without Layer 3 routing, hosts in separate VLANs cannot communicate directly; this is also stated in the report’s control questions. This lab’s successful pings are within each VLAN.

## Skills Demonstrated

- Layer 2 network segmentation with VLANs
- Cisco IOS VLAN creation and verification with `show vlan` and `show vlan brief`
- Intra-VLAN ICMP connectivity testing
- Recognizing default VLAN port-hardening considerations

## Notes

This is an academic lab based on university coursework, not professional work experience. The screenshots and Packet Tracer topology are included as academic evidence. Review them for personal or university information before public release.