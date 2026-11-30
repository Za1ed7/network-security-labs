# Lab: Wireless Networks, Equipment Configuration & Packet Simulation

> **Academic Lab** (University Coursework — Computer Networks & Information Security)  
> **Source Document:** `العمل المختبري رقم2 من الشبكات -.docx`  
> **Source title:** `ЛАБОРАТОРНАЯ РАБОТА №2` — wireless networks and network equipment configuration. The body evidence includes topology, VLAN/trunk CLI, ping, and Simulation PDU inspection.

## Objective

Study network topology setup, switch VLAN/trunk configuration, connectivity verification, and frame/packet header inspection in Cisco Packet Tracer Simulation Mode.

## Requirements

1. Build and inspect the network topology shown in Cisco Packet Tracer and configure switch VLANs and interfaces.
2. Verify VLAN and trunk status with `show vlan brief` and `show interfaces trunk`, then check ICMP connectivity with `ping`.
3. Inspect Ethernet II, IPv4, and ICMP header fields in Simulation Mode using PDU Information.

## Environment

- **Simulator:** Cisco Packet Tracer (Real-Time and Simulation modes; version not verified)
- **Devices shown:** `Router0` and `Router1` (`1841`); `Switch0`, `Switch1`, and `Switch2` (`2950-24`); `Access Point0` (`AccessPoint-PT`); `PC0`, `PC1`, `Laptop0`, `Laptop1`, `Tablet PC0`, and `Server0`
- **Topology file:** [lab-wireless-config.pkt](topology/lab-wireless-config.pkt)

### Observed VLAN, Trunk, Connectivity, and PDU Details

| Area | Observed evidence |
|---|---|
| `Switch1` VLANs | VLAN 1 (`default`), VLAN 2 (`VLAN2`), VLAN 3 (`VLAN3`), and VLAN 4 (`VLAN4`) are active. In the later `show vlan brief` capture, VLAN 2 lists `Fa0/3`, `Fa0/6`, and `Fa0/8`; VLAN 4 lists `Fa0/4`; VLAN 3 lists no ports. Remaining listed switch ports are in VLAN 1. |
| Trunk on `Switch1` and `Switch2` | `Fa0/1`; mode `on`; encapsulation `802.1q`; status `trunking`; native VLAN 1; allowed VLANs `1-4` |
| `PC0` ping | `ping 192.168.1.20`: 4/4 replies, 0% loss, TTL 128; RTT 0–3 ms, average 0 ms |
| Simulation PDU at `Switch1` | Ethernet II source `0050.0F12.1EB9`, destination `0090.2198.25A7`; IPv4 source `192.168.1.10`, destination `192.168.1.20`, TTL 128, protocol `0x01`; ICMP type `0x08`, code `0x00` |

## Implementation

The topology screenshot shows two routers, three switches, a wireless access point, wired hosts, a server, and wireless clients. The CLI evidence shows VLAN definitions, access-port assignments, and an 802.1Q trunk on `Switch1`; `Switch2` is also shown with a trunk and access ports. `show vlan brief` and `show interfaces trunk` outputs document the switch state. `PC0` successfully pings `192.168.1.20`, and Simulation Mode displays the Ethernet II, IPv4, and ICMP fields for the packet at `Switch1`.

The screenshots verify the documented local ping and switch state. They do not show routing configuration or establish inter-VLAN reachability; this README does not claim those results.

## Commands & Configuration

### Switch1 — VLAN Definitions

```ios
en
configure terminal
vlan 1
name VLAN1
ex
vlan 2
name VLAN2
ex
vlan 3
name VLAN3
ex
vlan 4
name VLAN4
exit
do show vlan brief
```

The attempt to rename default VLAN 1 is rejected by the switch with `Default VLAN 1 may not have its name changed.` VLANs 2–4 are named as shown.

### Switch1 — Access Ports and Trunk

```ios
interface fa0/1
switchport mode access
switchport access vlan 1
interface fa0/2
switchport mode access
switchport access vlan 2
interface fa0/3
switchport mode access
switchport access vlan 3
interface fa0/4
switchport mode access
switchport access vlan 4
interface fa0/1
switchport mode trunk
switchport trunk allowed vlan 1,2,3,4
show vlan brief
show interfaces trunk
```

The CLI screenshot includes an `802.1Q BPDU on non trunk` warning and a port blocking message before the trunk configuration is shown. The later trunk-status output reports `Fa0/1` trunking.

### Switch2 — Trunk and Access Ports

```ios
configure terminal
interface fa0/1
switchport mode trunk
switchport trunk allowed vlan 1,2,3,4
interface fa0/2
switchport mode access
switchport access vlan 2
interface fa0/3
switchport mode access
switchport access vlan 3
interface fa0/4
switchport mode access
switchport access vlan 4
exit
show interfaces trunk
```

The screenshot shows `show interfaces trunk` first attempted in configuration mode and rejected; after exiting to privileged EXEC mode, the command displays the trunk status.

### PC0 — Connectivity Check

```text
ping 192.168.1.20
```

## Evidence

| Screenshot | Evidence |
|---|---|
| [image1.png](screenshots/image1.png) | Network topology with routers, switches, access point, wired hosts, server, and wireless clients |
| [image2.png](screenshots/image2.png) | `Switch1` VLAN creation and VLAN table |
| [image3.png](screenshots/image3.png) | `Switch1` access-port and trunk configuration |
| [image4.png](screenshots/image4.png) | `Switch2` trunk/access configuration and trunk output |
| [image5.png](screenshots/image5.png) | `Switch1` VLAN and trunk verification |
| [image6.png](screenshots/image6.png) | `PC0` ping to `192.168.1.20` |
| [image7.png](screenshots/image7.png) | Detailed Simulation PDU fields at `Switch1` (Ethernet II, IPv4, ICMP) |
| Packet Tracer topology | [lab-wireless-config.pkt](topology/lab-wireless-config.pkt) |

The source DOCX contains one JPEG logo and nine PNG screenshots. Seven PNGs are included here for the requested evidence set. The additional cropped trunk-status capture repeats information shown in `image5.png`; the additional OSI Model overview is superseded by the detailed PDU field view in `image7.png`. All seven included screenshots have distinct SHA-256 hashes. No personal or professor names were visible in the included screenshots. The source DOCX is not included in this repository.

## Results & Security Observations

- **Connectivity:** `PC0` pinged `192.168.1.20` with 4/4 replies, 0% loss, TTL 128, and RTT 0–3 ms (average 0 ms).
- **Trunk verification:** `Fa0/1` is shown as trunking with 802.1Q encapsulation, native VLAN 1, and allowed VLANs 1–4 on `Switch1` and `Switch2`.
- **Packet inspection:** Simulation Mode shows Ethernet II source/destination MAC addresses, IPv4 source/destination addresses and TTL, and an ICMP Echo Request (`TYPE 0x08`).
- **Evidence scope:** The document header identifies Lab 2 as wireless networks and network equipment configuration. The body evidence is focused on topology, VLAN/trunk CLI, a ping, and packet inspection. The access-port configuration screenshot assigns `Fa0/2` to VLAN 2 and `Fa0/3` to VLAN 3, while the later `show vlan brief` screenshot lists `Fa0/3`, `Fa0/6`, and `Fa0/8` in VLAN 2 and no ports in VLAN 3; the captures do not reconcile this difference. The screenshots do not show wireless authentication settings or routing configuration, and do not demonstrate inter-VLAN reachability.
- **Security observation:** The captured trunk uses native VLAN 1 and allows VLANs 1–4. Several ports remain listed in VLAN 1; the screenshots do not establish whether those ports are unused. In production, assign an unused native VLAN, restrict allowed VLANs, disable or reassign unused ports, and use strong wireless authentication and encryption on access points. These hardening measures were not configured or tested in this lab.

## Skills Demonstrated

- Cisco Packet Tracer topology and Simulation Mode inspection
- VLAN creation and access-port assignment
- 802.1Q trunk configuration and verification
- ICMP reachability testing
- Ethernet II, IPv4, and ICMP PDU field analysis

## Notes

This is academic coursework and hands-on lab work, not professional work experience. The seven selected screenshots come from the source DOCX's nine PNG images; the excluded views are identified above. Personal names, student IDs, group numbers, and instructor names from the report cover are excluded from this README and commit.
