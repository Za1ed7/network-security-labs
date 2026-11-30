# Lab 03: Simple LAN with Switch and Hub

> **Academic Lab** (University Coursework — Computer Networks & Information Security)  
> **Source Lab:** `Лабораторная работа №3 — «Организация простейшей компьютерной сети с помощью коммутатора и концентратора»`

## Objective

Build and compare two basic local area networks in Cisco Packet Tracer: one using a Layer 2 switch and another using a Layer 1 hub. Observe host connectivity and packet-forwarding behavior in the simulator.

## Requirements

1. Launch Cisco Packet Tracer and inspect its workspace (`Задание 1`).
2. Build a four-PC LAN (`PC0`–`PC3`) connected through a `Switch 2960-24TT` (`Switch0`), configure static IPv4 addressing, and verify connectivity with `ping` (`Задание 2`).
3. Build a second four-PC LAN (`PC4`–`PC7`) connected through `Hub-PT` (`Hub0`) and verify connectivity with `ping` (`Задание 3`).
4. Compare packet transmission in the switch-based and hub-based LANs using `Simulation Mode` (`Задание 4`).

## Environment

- **Simulator:** Cisco Packet Tracer (version not verified)
- **Switch LAN:** Four `PC-PT` hosts (`PC0`–`PC3`) and one `Switch 2960-24TT` (`Switch0`)
- **Hub LAN:** Four `PC-PT` hosts (`PC4`–`PC7`) and one `Hub-PT` (`Hub0`)
- **Verified PC0 IPv4 configuration:** Static address `192.168.1.1`, subnet mask `255.255.255.0`, default gateway `0.0.0.0`, DNS server `0.0.0.0`
- **Topology file:** [lab-03-switch-and-hub.pkt](topology/lab-03-switch-and-hub.pkt)

## Implementation

### Task 1 — Inspect the Packet Tracer workspace

Cisco Packet Tracer was launched and its workspace is shown in the evidence.

### Task 2 — Build the switch-based LAN

Four PCs (`PC0`–`PC3`) were placed in the workspace. `PC0` was configured with the static IPv4 values listed above. A `Switch 2960-24TT` (`Switch0`) was added, and all four PCs were cabled to it. The report records connectivity checks from `PC0` to the other three hosts.

### Task 3 — Build the hub-based LAN

The report describes a second LAN with `PC4`–`PC7` connected through `Hub-PT` (`Hub0`). The evidence shows the hub topology and connectivity checks from `PC4` to `192.168.1.7` and `192.168.1.8`. The report’s screenshot placed under step 3.1 duplicates the PC0–PC3 placement image, so that duplicate is omitted; the distinct topology screenshot from step 3.2 is used here.

### Task 4 — Compare forwarding behavior

The Simulation Mode screenshot shows traffic associated with the switch and hub topologies. The report explains that the switch forwards a frame toward the target port, while the hub repeats it across its connected ports. The evidence demonstrates the forwarding comparison in the simulator; no packet sniffing exercise is claimed.

## Commands & Verification

The following `ping` commands are shown in the Packet Tracer PC Command Prompt screenshots:

From `PC0`:

```text
ping 192.168.1.2
ping 192.168.1.3
ping 192.168.1.4
```

From `PC4`:

```text
ping 192.168.1.7
ping 192.168.1.8
```

The screenshots show four replies for each target: `Sent = 4, Received = 4, Lost = 0 (0% loss)`, with `TTL=128`.

## Evidence

| Step | Evidence |
|---|---|
| Task 1 — Packet Tracer workspace | [image1.png](screenshots/image1.png) |
| Task 2.1 — Place PC0–PC3 | [image2.png](screenshots/image2.png) |
| Task 2.2 — PC0 static IPv4 configuration | [image3.png](screenshots/image3.png) |
| Task 2.3 — Place Switch0 | [image4.png](screenshots/image4.png) |
| Task 2.4 — Cable PCs to Switch0 | [image5.png](screenshots/image5.png) |
| Task 2.5 — PC0 ping tests | [image6.png](screenshots/image6.png) |
| Task 3.1–3.2 — PC4–PC7 and Hub0 topology (distinct step 3.2 screenshot) | [image7.png](screenshots/image7.png) |
| Task 3 — PC4 ping tests and connected Hub0 topology | [image8.png](screenshots/image8.png) |
| Task 4 — Simulation Mode switch vs. hub comparison | [image9.png](screenshots/image9.png) |

## Results & Security Observations

- The screenshots show successful `ping` replies for all listed targets in both LANs. Each displayed test reports four packets sent, four received, zero lost, and `TTL=128`.
- In the Simulation Mode comparison, the switch topology shows a frame directed toward a destination host, while the hub topology shows the frame repeated across connected links. This matches the report’s explanation of Layer 2 switch forwarding versus Layer 1 hub repetition.
- Hub-based segments expose traffic to all connected ports. This creates a passive observation risk for hosts sharing the segment; this lab discusses that risk but does not claim a separate sniffing exercise.

## Skills Demonstrated

- Basic LAN topology construction in Cisco Packet Tracer
- Static IPv4 host configuration
- ICMP connectivity checks with `ping`
- Simulation Mode packet-flow observation
- Comparing Layer 1 hub behavior with Layer 2 switch forwarding
- Recognizing the traffic exposure risk of hub-based segments

## Notes

This is an academic lab based on university coursework, not professional work experience. The screenshots and Packet Tracer topology are included as academic evidence. Review them for personal or university information before public release.