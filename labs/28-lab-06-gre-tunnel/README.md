# Lab 6: VPN Principles and GRE Tunneling Between LANs

> **Academic Lab** (University Coursework — Computer Networks & Information Security)  
> **Source Document:** `العمل المختبري رقم6.docx`  
> **Title discrepancy:** The cover carries an ACL topic title, while the Lab 6 section, goal, and screenshots document VPN principles and GRE tunnel (`Tunnel0`) setup and verification across `R1`, `R2`, and `R3`.

## Objective

Study VPN tunneling concepts and verify a GRE tunnel (`Tunnel0`) connecting the `192.168.0.0/24` and `192.168.7.0/24` LANs through an intermediate router path in Cisco Packet Tracer.

## Requirements

1. Build the three-router (`R1`, `R2`, `R3` — `Cisco 2911`) and two-switch (`S1`, `S2` — `Cisco 2960-24TT`) topology with `PC1` and `PC2`.
2. Configure router interfaces, GRE tunnel endpoints, and host IPv4 addressing.
3. Verify interface and tunnel status, tunnel reachability, cross-LAN connectivity, and the observed route with `show ip interface brief`, `ping`, and `tracert`.

## Environment

- **Simulator:** Cisco Packet Tracer (version not verified)
- **Devices shown:** 3 × `Cisco 2911` (`R1`, `R2`, `R3`), 2 × `Cisco 2960-24TT` (`S1`, `S2`), and 2 × `PC-PT` (`PC1`, `PC2`)
- **Topology file:** [lab-06-gre-tunnel.pkt](topology/lab-06-gre-tunnel.pkt)

### Observed Interfaces, Addressing, and Verification

| Device/interface or test | Observed value/result |
|---|---|
| `R1` — `GigabitEthernet0/0` | `192.168.0.1`, `up/up` |
| `R1` — `GigabitEthernet0/1` | `1.1.1.1`, `up/up` |
| `R1` — `GigabitEthernet0/2` | Unassigned, administratively down/down |
| `R1` — `Tunnel0` | `10.10.10.1`, `up/up` |
| `R1` — `Vlan1` | Unassigned, administratively down/down |
| `R3` — `GigabitEthernet0/0` | `2.2.2.2`, `up/up` |
| `R3` — `GigabitEthernet0/1` | `192.168.7.1`, `up/up` |
| `R3` — `GigabitEthernet0/2` | Unassigned, administratively down/down |
| `R3` — `Tunnel0` | `10.10.10.2`, `up/up` |
| `R3` — `Vlan1` | Unassigned, administratively down/down |
| `PC1` — `FastEthernet0` | `192.168.7.2` / `255.255.255.0`; gateway `192.168.7.1`; DNS `0.0.0.0` |
| `PC2` — `FastEthernet0` | `192.168.0.2` / `255.255.255.0`; gateway `192.168.0.1`; DNS `0.0.0.0` |
| `R1` tunnel ping | `ping 10.10.10.2`: 5/5 replies (100%) |
| `PC1` cross-LAN ping | `ping 192.168.0.2`: 4/4 replies (0% loss, TTL 126) |
| `PC1` traceroute | `192.168.7.1` → `10.10.10.1` → `192.168.0.2` |

## Implementation

The report screenshots show the `R1`–`R2`–`R3` topology with `PC1` and `PC2` at opposite LANs. They show `R1` and `R3` interface status, `Tunnel0` addresses and state, static IPv4 settings on both PCs, a successful ping from `R1` to `10.10.10.2`, and ping/traceroute checks from `PC1` to `PC2`.

The screenshots document verification output, not the full GRE tunnel configuration commands. This README therefore records the observed tunnel endpoints and test results without reconstructing configuration that is not visible.

## Commands & Configuration

### Router Interface and Tunnel Verification

```ios
en
show ip interface brief
ping 10.10.10.2
```

### PC1 Reachability and Path Checks

```text
ping 192.168.0.2
tracert 192.168.0.2
```

## Evidence

| Screenshot | Evidence |
|---|---|
| [image1.png](screenshots/image1.png) | Three-router path through `R2`, with switches and the two endpoint PCs |
| [image2.png](screenshots/image2.png) | `R1` interface status, including `Tunnel0` at `10.10.10.1` |
| [image3.png](screenshots/image3.png) | `R3` interface status, including `Tunnel0` at `10.10.10.2` |
| [image4.png](screenshots/image4.png) | `R1` interface status and ping to `10.10.10.2` |
| [image5.png](screenshots/image5.png) | `PC1` IPv4 address and gateway |
| [image6.png](screenshots/image6.png) | `PC2` IPv4 address and gateway |
| [image7.png](screenshots/image7.png) | `PC1` ping to `192.168.0.2` and traceroute output |
| [image8.png](screenshots/image8.png) | Enlarged traceroute hops from `PC1` to `PC2` |
| Packet Tracer topology | [lab-06-gre-tunnel.pkt](topology/lab-06-gre-tunnel.pkt) |

All eight extracted screenshots have distinct SHA-256 hashes. No personal, student, or instructor names were visible in the screenshots reviewed. Identifying details on the DOCX cover are excluded; the DOCX itself is not included in this repository.

## Results & Security Observations

- **Tunnel reachability:** `R1` pinged `10.10.10.2` with 5/5 replies (100%). The screenshots show `Tunnel0` at `10.10.10.1` on `R1` and `10.10.10.2` on `R3`, both `up/up`.
- **Cross-LAN reachability:** `PC1` pinged `192.168.0.2` with 4/4 replies (0% loss, TTL 126).
- **Observed path:** `tracert 192.168.0.2` showed hops through `192.168.7.1`, then `10.10.10.1`, and finally `192.168.0.2`.
- **Evidence scope:** The cover prints an ACL topic title, but the lab section, stated goal, and eight screenshots concern GRE tunneling. The screenshots show interface/tunnel status and verification commands, not the full GRE configuration. No unsupported commands or tunnel parameters are inferred.
- **Security observation:** GRE encapsulates packets but does not encrypt them or provide confidentiality on its own. Production GRE tunnels should be paired with IPsec (for example, GRE over IPsec), strong endpoint authentication, and appropriate access controls. `GigabitEthernet0/2` and `Vlan1` are shown administratively down/down on both edge routers; their operational purpose is not otherwise established here.

## Skills Demonstrated

- Reviewing a multi-router GRE tunnel topology
- Auditing router and tunnel interface state with `show ip interface brief`
- Verifying tunnel and cross-LAN reachability with `ping`
- Tracing packet paths with `tracert`
- Understanding the confidentiality limits of GRE

## Notes

This is academic coursework and hands-on lab work, not professional work experience. The Packet Tracer version is not verified. The report cover and body use different topic titles; this README follows the GRE content shown in the lab section and screenshots.
