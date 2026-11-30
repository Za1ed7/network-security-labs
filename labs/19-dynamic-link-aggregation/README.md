# Lab 08: Dynamic Link Aggregation with LACP (Star Topology)

> **Academic Lab** (University Coursework — Computer Networks & Information Security)  
> **Source Lab:** `Лабораторная работа №8 — «Динамическое агрегирование каналов»`

## Objective

Build a star-topology switching network connecting three Layer 2 access switches to a central Layer 3 multilayer switch in Cisco Packet Tracer, and verify dynamic link aggregation using LACP `active` and `passive` modes.

## Requirements

1. Assemble a star topology with one `Cisco 3560-24PS` (`Multilayer Switch0`) connected by dual parallel links to three `Cisco 2960-24TT` switches (`Switch0`, `Switch1`, `Switch2`) (`Задание 1`).
2. Configure dynamic LACP EtherChannels (`Port-channel 1`, `Port-channel 2`, `Port-channel 3`) in `active` mode on `Multilayer Switch0`.
3. Configure the corresponding LACP channel group on the Layer 2 switches in `passive` mode. The evidence specifically shows `Switch1` configuring group 2 and saving it.
4. Verify the three port-channel states on `Multilayer Switch0` with `show etherchannel summary`.

## Environment

- **Simulator:** Cisco Packet Tracer (version not verified)
- **Devices:** One `Cisco 3560-24PS` (`Multilayer Switch0`) and three `Cisco 2960-24TT` switches (`Switch0`, `Switch1`, `Switch2`)
- **Topology file:** [lab-08-dynamic-link-aggregation.pkt](topology/lab-08-dynamic-link-aggregation.pkt)

### Verified LACP Port-Channel Allocation on Multilayer Switch0

| Port-channel | Summary state | Protocol | Mode shown in configuration | Member ports |
|---|---|---|---|---|
| `Po1` | `SU` | LACP | `active` | `Fa0/1(P)`, `Fa0/2(P)` |
| `Po2` | `SU` | LACP | `active` | `Fa0/3(P)`, `Fa0/4(P)` |
| `Po3` | `SU` | LACP | `active` | `Fa0/5(P)`, `Fa0/6(P)` |

On `Switch1`, the screenshot shows `Fa0/1`–`Fa0/2` assigned to channel group 2 in passive mode. The evidence does not show the passive configuration on `Switch0` or `Switch2`.

## Implementation

The Packet Tracer topology shows a central 3560 multilayer switch connected to three 2960 access switches, with two parallel links on each branch. The `Multilayer Switch0` running-configuration excerpt shows `channel-group 1 mode active` on `Fa0/1`–`Fa0/2`; it shows `channel-protocol lacp` and active channel groups 2 and 3 on `Fa0/3`–`Fa0/6`.

The `Switch1` CLI screenshot shows `Fa0/1`–`Fa0/2` configured for LACP and `channel-group 2 mode passiv`, followed by `wr mem`. The final `show etherchannel summary` output on the central switch reports three LACP port-channels (`Po1(SU)`, `Po2(SU)`, and `Po3(SU)`) with all six member ports bundled (`P`).

## Commands & Configuration

The following commands and configuration lines are visible in the screenshots.

### Multilayer Switch0 — Observed Configuration Excerpt

```ios
interface FastEthernet0/1
 channel-group 1 mode active
interface FastEthernet0/2
 channel-group 1 mode active
interface FastEthernet0/3
 channel-protocol lacp
 channel-group 2 mode active
interface FastEthernet0/4
 channel-protocol lacp
 channel-group 2 mode active
interface FastEthernet0/5
 channel-protocol lacp
 channel-group 3 mode active
interface FastEthernet0/6
 channel-protocol lacp
 channel-group 3 mode active
```

### Switch1 — LACP Configuration

```ios
en
conf t
interface range fa0/1-2
channel-protocol lacp
channel-group 2 mode passiv
end
wr mem
```

### Multilayer Switch0 — Verification

```ios
show etherchannel summary
```

## Evidence

| Step | Evidence |
|---|---|
| 1 — Star topology with central multilayer switch and three access switches | [image1.png](screenshots/image1.png) |
| 2 — Multilayer Switch0 running-configuration excerpt for Port-channel 1–3 | [image2.png](screenshots/image2.png) |
| 3 — Switch1 channel group 2 in passive mode and configuration save | [image3.png](screenshots/image3.png) |
| 4 — Multilayer Switch0 `show etherchannel summary` for all three bundles | [image4.png](screenshots/image4.png) |
| Packet Tracer topology | [lab-08-dynamic-link-aggregation.pkt](topology/lab-08-dynamic-link-aggregation.pkt) |

## Results & Reliability / Security Observations

- **Dynamic LACP bundles:** `show etherchannel summary` reports three channel groups and three aggregators. `Po1(SU)`, `Po2(SU)`, and `Po3(SU)` are Layer 2 port-channels in use; the protocol column shows `LACP`. All six listed member ports carry the `(P)` bundled flag.
- **Active/passive evidence:** The central switch configuration shows `active` mode for all three groups. `Switch1` shows channel group 2 configured with the captured spelling `passiv`; the summary confirms that `Po2` formed using LACP. Passive-mode configuration is not shown for the other access switches.
- **Scope:** The screenshots show no end hosts, host IP addressing, `ping` tests, or link-failure tests. No traffic reachability or failover result is claimed.
- **Operational consideration:** LACP negotiates aggregation with a peer and can help identify incompatible channel settings. This lab does not test a mismatched configuration or demonstrate loop prevention. Unconfigured `Fa0/7`–`Fa0/10` are visible in the central switch excerpt; disabling unused ports is a production hardening recommendation, not a change shown in this lab.

## Skills Demonstrated

- Star-topology interconnection of Layer 2 access switches to a Layer 3 multilayer switch
- Dynamic link aggregation with LACP `active` and `passive` modes
- Cisco IOS interface range configuration and configuration persistence
- EtherChannel state auditing with `show etherchannel summary`
- Distinguishing configuration evidence from untested reachability and failover claims

## Notes

This is an academic lab based on university coursework, not professional work experience. The screenshots and Packet Tracer topology are included as academic evidence. Review them for personal or university information before public release.