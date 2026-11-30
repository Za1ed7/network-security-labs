# Lab 09: Layer 3 Switching and Inter-VLAN Routing (SVIs)

> **Academic Lab** (University Coursework — Computer Networks & Information Security)  
> **Source Lab:** `Лабораторная работа №9 — «Использование коммутаторов третьего уровня для построения компьютерных сетей»`

## Objective

Study and configure a Cisco 3560-24PS multilayer switch in Cisco Packet Tracer to perform inter-VLAN routing using Switch Virtual Interfaces (SVIs) and `ip routing`, comparing Layer 3 switching with Layer 2 switching.

## Requirements

1. Build a topology with one `Cisco 3560-24PS` (`Multilayer Switch0`) and three hosts (`PC0`, `PC1`, `PC2`) connected to separate switch ports (`Задание 1`).
2. Assign switch access ports to VLANs 2, 3, and 4, and configure corresponding SVIs with IPv4 gateway addresses.
3. Enable Layer 3 routing on the switch with `ip routing`.
4. Verify VLAN membership with `show vlan brief`, visible physical interface states with `show ip interface brief`, and connectivity using the captured `ping` tests.

## Environment

- **Simulator:** Cisco Packet Tracer (version not verified)
- **Devices:** One `Cisco 3560-24PS` multilayer switch (`Multilayer Switch0`) and three `PC-PT` hosts (`PC0`, `PC1`, `PC2`)
- **Topology file:** [lab-09-layer-3-switching.pkt](topology/lab-09-layer-3-switching.pkt)

### Verified VLAN and SVI Allocation

| VLAN | Name in output | Status | Access port | SVI address / mask |
|---|---|---|---|---|
| 2 | `VLAN2` | Active | `Fa0/1` | `192.168.2.1` / `255.255.255.0` |
| 3 | `VLAN3` | Active | `Fa0/2` | `192.168.3.1` / `255.255.255.0` |
| 4 | `VLAN$` | Active | `Fa0/3` | `192.168.4.1` / `255.255.255.0` |
| 1 | `default` | Active | `Fa0/4`–`Fa0/24`, `Gig0/1`, `Gig0/2` | — |

`VLAN$` is the exact name displayed for VLAN 4 in `show vlan brief`. The report screenshots do not include host IP configuration dialogs; only the ping target addresses listed below are recorded for `PC0`.

## Implementation

The topology shows `PC0`, `PC1`, and `PC2` connected to separate ports on `Multilayer Switch0`. The captured configuration assigns gateway addresses to SVIs for VLANs 2, 3, and 4, enables the SVIs, and enables `ip routing`. The VLAN output confirms access-port membership for `Fa0/1`–`Fa0/3`.

The `show ip interface brief` capture shows the physical ports `Fa0/1`–`Fa0/3` as `up/up` and `Fa0/4`–`Fa0/21` as `down/down`. The output is paused at `--More--` before any SVI rows are displayed; the SVI addresses are evidenced by the configuration screenshot instead.

Connectivity checks were run from `PC0` to `192.168.3.2` and `192.2.2.1`. No VLAN 4 ping test or host IP configuration screen is included in the report.

## Commands & Configuration

The following commands are visible in the screenshots.

### Multilayer Switch0 — SVI and Routing Configuration

```ios
configure terminal
interface vlan 2
ip address 192.168.2.1 255.255.255.0
no shutdow
exit
interface vlan 3
ip address 192.168.3.1 255.255.255.0
no shutdown
exit
interface vlan 4
ip address 192.168.4.1 255.255.255.0
no shutdown
exit
ip routing
```

The captured `no shutdow` spelling is preserved as shown; the switch accepted it and continued to the next configuration line.

### Multilayer Switch0 — Verification

```ios
show vlan brief
show ip interface brief
```

### PC0 — Connectivity Checks

```text
ping 192.168.3.2
ping 192.2.2.1
```

VLAN creation and access-port assignments for `Fa0/1`–`Fa0/3` are confirmed by `show vlan brief`; their configuration commands are not shown in the captured CLI evidence.

## Evidence

| Step | Evidence |
|---|---|
| 1 — Layer 3 switching topology | [image1.png](screenshots/image1.png) |
| 2 — SVI addresses, `no shutdow`/`no shutdown`, and `ip routing` configuration | [image2.png](screenshots/image2.png) |
| 3 — `show vlan brief` output for VLANs 1–4 and port membership | [image3.png](screenshots/image3.png) |
| 4 — Physical interface states through `Fa0/21`; output paused at `--More--` | [image4.png](screenshots/image4.png) |
| 5 — PC0 ping tests to `192.168.3.2` and `192.2.2.1` | [image5.png](screenshots/image5.png) |
| Packet Tracer topology | [lab-09-layer-3-switching.pkt](topology/lab-09-layer-3-switching.pkt) |

## Results & Security Observations

- **Inter-VLAN routing:** From `PC0`, the first ping run to `192.168.3.2` received no replies. In the next run, three of four probes received replies (`25% loss`, `TTL=127`). The TTL is consistent with one Layer 3 hop through the multilayer switch. The screenshot captures this result, not a loss-free ping.
- **Gateway response:** A later `ping 192.2.2.1` received four `Destination host unreachable` replies from `192.168.2.1` (`100% loss`). The screenshot also shows an earlier attempt to the same target timing out.
- **VLAN and port states:** `show vlan brief` shows VLANs 2 (`VLAN2`), 3 (`VLAN3`), and 4 (`VLAN$`) active on `Fa0/1`, `Fa0/2`, and `Fa0/3`. It lists `Fa0/4`–`Fa0/24` and `Gig0/1`–`Gig0/2` in VLAN 1 (`default`). The visible physical states `Fa0/4`–`Fa0/21` are down/down; the command output is paginated before later physical ports or SVI status appear.
- **Segmentation consideration:** Enabling `ip routing` permits inter-VLAN routing. Production networks should apply appropriate Layer 3 ACLs on SVIs where communication between VLANs needs restriction. Unused switch ports should also be disabled and placed in an appropriate unused VLAN; this hardening is not shown as performed here.
- **Scope:** No host IP configuration dialogs, VLAN 4 reachability tests, or tests beyond the two captured `PC0` ping destinations are documented.

## Skills Demonstrated

- Layer 3 multilayer switching with a Cisco 3560
- Switch Virtual Interface IPv4 configuration
- Enabling inter-VLAN routing with `ip routing`
- VLAN membership and physical interface state verification
- Inter-VLAN ping testing and interpreting TTL and gateway unreachable responses
- Identifying SVI ACL and unused-port hardening considerations

## Notes

This is an academic lab based on university coursework, not professional work experience. The screenshots and Packet Tracer topology are included as academic evidence. Review them for personal or university information before public release.