# Lab 10: Dynamic Host Configuration Protocol (DHCP) on Cisco Router

> **Academic Lab** (University Coursework — Computer Networks & Information Security)  
> **Source Lab:** `Лабораторная работа №10` — Task 1 documents configuring a DHCP server on a Cisco 1841 router. The DOCX title line mistakenly carries over Lab 03’s title, `«Организация простейшей компьютерной сети с помощью коммутатора и концентратора»`; the task text, CLI evidence, and screenshots below concern DHCP configuration on `Router0`.

## Objective

Build a switched local area network in Cisco Packet Tracer and configure a Cisco 1841 router as a DHCP server to assign IPv4 addressing parameters to clients automatically.

## Requirements

1. Assemble a topology with one `Cisco 1841` router (`Router0`), one `Cisco 2960-24TT` switch (`Switch0`), and three hosts (`PC0`, `PC1`, `PC2`) (`Задание 1`).
2. Configure and activate `Router0`’s `FastEthernet0/0` interface at `192.168.1.1/24`.
3. Configure a `DHCP` pool for `192.168.1.0/24`, with default gateway `192.168.1.1` and DNS server `8.8.8.8`. Exclude `192.168.1.1` and `192.168.1.100`, then save the configuration with `wr mem`.
4. Enable DHCP on `PC0`, verify its assigned lease, and test LAN connectivity with `ping`.

## Environment

- **Simulator:** Cisco Packet Tracer (version not verified)
- **Devices:** One `Cisco 1841` (`Router0`), one `Cisco 2960-24TT` switch (`Switch0`), and three `PC-PT` hosts (`PC0`, `PC1`, `PC2`)
- **Topology file:** [lab-10-dhcp.pkt](topology/lab-10-dhcp.pkt)

### Verified Addressing and DHCP Parameters

| Device or setting | Verified value |
|---|---|
| `Router0` — `FastEthernet0/0` | `192.168.1.1` / `255.255.255.0`; gateway and DHCP server |
| DHCP pool `DHCP` | Network `192.168.1.0` / `255.255.255.0`; default router `192.168.1.1`; DNS `8.8.8.8` |
| Excluded addresses | `192.168.1.100` and `192.168.1.1` |
| `PC0` — `FastEthernet0`, DHCP | Leased `192.168.1.2` / `255.255.255.0`; gateway `192.168.1.1`; DNS `8.8.8.8` |
| Other ping destinations | `192.168.1.3` and `192.168.1.4` responded to PC0; host IP dialogs are not shown |

## Implementation

The completed topology shown in Screenshot 1 contains `Router0`, `Switch0`, and `PC0`–`PC2`; this is the topology evidence even though the screenshot’s Russian caption calls it the Packet Tracer workspace.

`Router0`’s `FastEthernet0/0` was enabled and assigned `192.168.1.1/24`. The router was configured with a DHCP pool named `DHCP`, network `192.168.1.0/24`, default router `192.168.1.1`, and DNS server `8.8.8.8`. The addresses `192.168.1.100` and `192.168.1.1` were excluded, and the configuration was saved with `wr mem`.

`PC0` is shown in DHCP mode with lease `192.168.1.2/24`, gateway `192.168.1.1`, and DNS `8.8.8.8`. From `PC0`, pings to `192.168.1.3` and `192.168.1.4` each received four replies. The report does not show IP configuration dialogs for `PC1` or `PC2` or a DHCP binding table, so the ping destinations are not attributed to specific peer hosts here.

## Commands & Configuration

The following commands are visible in the screenshots.

### Router0 Interface, DHCP Pool, and Exclusions

```ios
en
configure terminal
int fa0/0
no shutdown
ip address 192.168.1.1 255.255.255.0
exit
ip dhcp pool DHCP
network 192.168.1.0 255.255.255.0
default-router 192.168.1.1
dns-server 8.8.8.8
exit
ip dhcp excluded-address 192.168.1.100
ip dhcp excluded-address 192.168.1.1
exit
wr mem
```

### PC0 Connectivity Checks

```text
ping 192.168.1.3
ping 192.168.1.4
```

## Evidence

| Step | Evidence |
|---|---|
| 1 — Completed Router0, Switch0, and PC0–PC2 topology | [image1.png](screenshots/image1.png) |
| 2 — Router0 `FastEthernet0/0` activation and address | [image2.png](screenshots/image2.png) |
| 3 — DHCP pool network, default router, and DNS settings | [image3.png](screenshots/image3.png) |
| 4 — Excluded addresses and configuration save | [image4.png](screenshots/image4.png) |
| 5 — PC0 DHCP lease and network parameters | [image5.png](screenshots/image5.png) |
| 6 — PC0 pings to `192.168.1.3` and `192.168.1.4` | [image6.png](screenshots/image6.png) |
| Packet Tracer topology | [lab-10-dhcp.pkt](topology/lab-10-dhcp.pkt) |

## Results & Security Observations

- **DHCP lease delivery:** `PC0` received `192.168.1.2` with mask `255.255.255.0`, default gateway `192.168.1.1`, and DNS server `8.8.8.8` in the captured DHCP-mode configuration screen.
- **LAN connectivity:** Pings from `PC0` to `192.168.1.3` and `192.168.1.4` each show four replies (`0% loss`, `TTL=128`). The report does not identify which peer host owns either address.
- **Address exclusions:** The router configuration excludes `192.168.1.1` and the single address `192.168.1.100`. No lease table or behavior for other clients is shown.
- **Security observation:** DHCP does not authenticate clients or servers by default. On managed access switches, DHCP snooping can help block rogue DHCP server replies when uplinks are configured as trusted and client-facing ports as untrusted. This control is a recommendation; it was not configured or tested in this lab.

## Skills Demonstrated

- Cisco IOS router interface setup and configuration persistence
- DHCP pool configuration with network, default router, and DNS parameters
- DHCP address exclusions
- Client lease verification
- Intra-subnet ICMP connectivity testing
- Recognizing rogue-DHCP mitigation controls

## Notes

This is an academic lab based on university coursework, not professional work experience. The DOCX title line is a template carry-over from Lab 03; the task description and evidence concern a DHCP server configured on `Router0`. The screenshots and Packet Tracer topology are included as academic evidence. Review them for personal or university information before public release.