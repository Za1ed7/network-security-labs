# Lab 07: Static Link Aggregation (EtherChannel)

> **Academic Lab** (University Coursework — Computer Networks & Information Security)  
> **Source Lab:** `Лабораторная работа №7 — «Статическое агрегирование каналов»`

## Objective

Study and configure static Layer 2 link aggregation (EtherChannel `mode on`) between two Cisco switches in Cisco Packet Tracer. The two physical links are bundled into one logical `Port-channel 1` for increased aggregate bandwidth and link redundancy.

## Requirements

1. Build a topology with `Switch0` and `Switch1` connected by two parallel links (`Fa0/1` and `Fa0/2`), with end hosts `PC0` and `PC1` (`Задание 1`).
2. Bundle `FastEthernet0/1` and `FastEthernet0/2` into `Port-channel 1` using static EtherChannel (`channel-group 1 mode on`) and save the configuration (`write memory`).
3. Verify the channel using `show etherchannel summary`.
4. Configure static IPv4 addresses on `PC0` and `PC1` in the same subnet and test connectivity with `ping`.
5. Simulate a member-link failure by administratively shutting down `FastEthernet0/2` (`shutdown`).

## Environment

- **Simulator:** Cisco Packet Tracer (version not verified)
- **Devices:** Two `Cisco 2960-24TT` switches (`Switch0`, `Switch1`) and two `PC-PT` hosts (`PC0`, `PC1`)
- **Topology file:** [lab-07-static-link-aggregation.pkt](topology/lab-07-static-link-aggregation.pkt)

### Verified Addressing and Channel Allocation

| Device / interface | Verified configuration or state |
|---|---|
| `PC0` / `FastEthernet0` | Static IPv4 `192.168.1.1` / `255.255.255.0`; gateway `0.0.0.0`; DNS `0.0.0.0` |
| `PC1` / `FastEthernet0` | Static IPv4 `192.168.1.2` / `255.255.255.0`; gateway `0.0.0.0`; DNS `0.0.0.0` |
| `Switch0` / `Port-channel 1` (`Po1`) | Layer 2 and in use (`SU`); static protocol (`-`); `Fa0/1(P)` and `Fa0/2(P)` bundled |
| `Switch0` / `FastEthernet0/3` | Link state reported as up in the CLI output; connected to the host-side link in the topology |

## Implementation

`PC0` and `PC1` were placed at opposite ends of two Cisco 2960 switches connected by two parallel links. On `Switch0`, `Fa0/1` and `Fa0/2` were grouped in `Port-channel 1` with static `mode on`, and the configuration was saved with `write memory`. The `show etherchannel summary` output reports one channel group, `Po1(SU)`, protocol `-`, and both member links marked `(P)`.

Static IPv4 addresses were configured on both PCs, and the baseline connection was tested from `PC0` to `192.168.1.2`. The report then shows `FastEthernet0/2` administratively shut down to simulate a member-link failure. It does not include a post-shutdown ping or a post-shutdown EtherChannel summary, so continued connectivity or the resulting port-channel state is not claimed here.

## Commands & Configuration

The following commands are visible in the screenshots.

### Switch0 Static EtherChannel Configuration and Verification

```ios
en
configure terminal
interface range fa0/1 - 2
channel-group 1 mode on
end
write memory
show etherchannel summary
```

### PC0 Connectivity Check

```text
ping 192.168.1.2
```

### Link-Failure Simulation

```ios
configure terminal
interface fa0/2
shutdown
```

## Evidence

| Step | Evidence |
|---|---|
| 1 — Two-switch topology with parallel links and end hosts | [image1.png](screenshots/image1.png) |
| 2 — EtherChannel configuration, save, and `show etherchannel summary` | [image2.png](screenshots/image2.png) |
| 3 — PC0 and PC1 static IPv4 configuration | [image3.png](screenshots/image3.png) |
| 4 — PC0 ping to `192.168.1.2` | [image4.png](screenshots/image4.png) |
| 5 — Shutdown of `FastEthernet0/2` | [image5.png](screenshots/image5.png) |
| Packet Tracer topology | [lab-07-static-link-aggregation.pkt](topology/lab-07-static-link-aggregation.pkt) |

## Results & Reliability / Security Observations

- **Static EtherChannel:** `show etherchannel summary` reports one channel group and one aggregator. `Po1(SU)` identifies a Layer 2 port-channel in use; `Protocol: -` and the two member ports `Fa0/1(P)` and `Fa0/2(P)` are consistent with static aggregation.
- **Baseline connectivity:** The captured `ping 192.168.1.2` from `PC0` received four replies (`Sent = 4, Received = 4, Lost = 0`, `0% loss`, `TTL=128`).
- **Link-failure simulation:** `FastEthernet0/2` was administratively shut down; the CLI reports its line protocol down. No post-shutdown ping or `show etherchannel summary` is present in the report, so failover connectivity was not verified in the captured evidence.
- **Operational consideration:** Static `mode on` does not negotiate channel formation with a protocol; the summary displays protocol `-`. A peer-side mismatch can create operational risk, including loops or traffic loss. Dynamic LACP is generally preferred where negotiation and mismatch detection are required. These are general deployment considerations, not outcomes tested by this lab.

## Skills Demonstrated

- Layer 2 static link aggregation with EtherChannel
- Cisco IOS `interface range` configuration and configuration persistence
- EtherChannel state auditing with `show etherchannel summary`
- ICMP reachability testing
- Understanding the limits of captured link-failure testing

## Notes

This is an academic lab based on university coursework, not professional work experience. The screenshots and Packet Tracer topology are included as academic evidence. Review them for personal or university information before public release.