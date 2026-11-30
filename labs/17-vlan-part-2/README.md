# Lab 06: VLAN Trunking Across Multiple Switches (Part 2)

> **Academic Lab** (University Coursework — Computer Networks & Information Security)  
> **Source Lab:** `Лабораторная работа №6 — «Изучение технологии виртуальных локальных сетей VLAN. Часть 2»`

## Objective

Extend VLAN segmentation across two Layer 2 switches in Cisco Packet Tracer using an IEEE 802.1Q trunk link, an allowed-VLAN list, and verification of cross-switch intra-VLAN reachability and inter-VLAN isolation.

## Requirements

1. Launch Cisco Packet Tracer and inspect the workspace (`Задание 1`).
2. Build a topology with two `Cisco 2960-24TT` switches (`Switch0`, `Switch0(1)`) and eight hosts (`PC0`–`PC3`, `PC0(1)`–`PC3(1)`), grouped into VLAN 2 (`professors`) and VLAN 3 (`students`) (`Задание 2`).
3. Interconnect the switches with a trunk carrying VLAN 2 and VLAN 3. The captured trunk output verifies `GigabitEthernet0/1` on `Switch0` in trunk mode with 802.1Q encapsulation and VLANs 2–3 allowed.
4. Verify VLAN membership using `show vlan brief`, trunk state using `show interfaces trunk`, cross-switch same-VLAN reachability, and different-VLAN isolation using `ping`.

## Environment

- **Simulator:** Cisco Packet Tracer (version not verified)
- **Devices:** Two `Cisco 2960-24TT` switches (`Switch0`, `Switch0(1)`) and eight `PC-PT` hosts (`PC0`, `PC1`, `PC2`, `PC3`, `PC0(1)`, `PC1(1)`, `PC2(1)`, `PC3(1)`)
- **Topology file:** [lab-06-vlan-part-2.pkt](topology/lab-06-vlan-part-2.pkt)

### Verified VLAN and Trunk Allocation

| Segment | Name / status | Verified ports and hosts | Verified test |
|---|---|---|---|
| VLAN 2 | `professors`, active | `Switch0`: `Fa0/1`, `Fa0/2`; hosts `PC0`, `PC2`. The topology also shows `PC0(1)` and `PC2(1)` in this segment on the second switch. | `PC0` successfully pinged `PC0(1)` at `192.168.2.3` across the trunk. |
| VLAN 3 | `students`, active | `Switch0`: `Fa0/3`, `Fa0/4`; hosts `PC1`, `PC3`. The topology also shows `PC1(1)` and `PC3(1)` in this segment on the second switch. | `PC0` ping to `PC1` at `192.168.3.1` failed across VLANs. |
| Trunk | `GigabitEthernet0/1` on `Switch0` | Mode `on`; encapsulation `802.1q`; status `trunking`; native VLAN `1`; allowed VLANs `2-3`; VLANs `2,3` active and in Spanning Tree forwarding state. | Verified by `show interfaces trunk`. |
| VLAN 1 | `default`, active | `Switch0`: `Fa0/5`–`Fa0/24`, `Gig0/2` appear in the default VLAN output. | Unused ports remain assigned to VLAN 1 in the captured output. |

The screenshots show the topology and ping destinations but do not show host IP configuration screens. This README therefore records only the observed ping target addresses and does not infer other host addresses.

## Implementation

The topology places two 2960 switches and eight PCs into two visually separated VLAN groups. The captured `show vlan brief` output on `Switch0` confirms VLAN 2 (`professors`) on `Fa0/1`–`Fa0/2` and VLAN 3 (`students`) on `Fa0/3`–`Fa0/4`. The `show interfaces trunk` output confirms that `GigabitEthernet0/1` on `Switch0` is trunking with 802.1Q encapsulation, native VLAN 1, and only VLANs 2–3 allowed; both are active and forwarding in STP.

Connectivity testing shows two successful `PC0` pings to `192.168.2.3` in VLAN 2 across the trunk. A ping from `PC0` to `192.168.3.1` in VLAN 3 timed out. The screenshots show verification outputs and ping commands, but not the switch configuration commands used to set access-port membership or trunk settings.

## Commands & Verification

Only commands visible in the screenshots are listed.

On `Switch0`:

```ios
show vlan brief
show interfaces trunk
```

From `PC0`:

```text
ping 192.168.2.3
ping 192.168.3.1
```

VLAN access-port membership, trunk mode (`on`), 802.1Q encapsulation, and the allowed VLAN filter (`2-3`) are verified in the captured `show` command outputs. Their configuration commands are not visible in the evidence and are not reproduced here.

## Evidence

| Step | Evidence |
|---|---|
| 1 — Cisco Packet Tracer workspace | [image1.png](screenshots/image1.png) |
| 2.1 — Two-switch VLAN topology with eight hosts | [image2.png](screenshots/image2.png) |
| 2.2 — `show vlan brief` VLAN membership on Switch0 | [image3.png](screenshots/image3.png) |
| 2.3 — `show interfaces trunk` on Switch0 | [image4.png](screenshots/image4.png) |
| 2.4 — Cross-switch VLAN 2 ping to `192.168.2.3` | [image5.png](screenshots/image5.png) |
| 2.5 — Cross-VLAN ping to `192.168.3.1` times out | [image6.png](screenshots/image6.png) |
| Packet Tracer topology | [lab-06-vlan-part-2.pkt](topology/lab-06-vlan-part-2.pkt) |

## Results & Security Observations

- **802.1Q trunk:** `show interfaces trunk` reports `Gig0/1` as `on`, `802.1q`, and `trunking`, with native VLAN 1. VLANs `2-3` are allowed, active, and in the Spanning Tree forwarding state.
- **Cross-switch intra-VLAN reachability:** Two consecutive pings from `PC0` to `192.168.2.3` succeed with four replies each (`0% loss`, `TTL=128`), supporting same-VLAN connectivity across the trunk.
- **Inter-VLAN isolation:** A ping from `PC0` in VLAN 2 to `192.168.3.1` in VLAN 3 returns four timeouts (`100% loss`). The lab has no Layer 3 router shown to route between these VLANs.
- **Allowed-VLAN filtering:** The trunk output shows only VLANs `2-3` allowed, rather than all VLANs. This limits which VLAN traffic is carried over this trunk in the observed configuration.
- **Hardening observations:** The trunk’s native VLAN is 1, and `show vlan brief` shows unused ports remaining in VLAN 1. Production hardening can use a dedicated unused VLAN, disable unused ports, move the native VLAN away from VLAN 1, and disable DTP. These hardening changes are recommendations only and are not shown as performed in this lab.

## Skills Demonstrated

- Multi-switch VLAN topology design
- IEEE 802.1Q trunk verification with `show interfaces trunk`
- Allowed-VLAN filtering verification
- Cross-switch intra-VLAN reachability testing
- Inter-VLAN isolation testing
- Identifying native VLAN and unused-port hardening considerations

## Notes

This is an academic lab based on university coursework, not professional work experience. The screenshots and Packet Tracer topology are included as academic evidence. Review them for personal or university information before public release.