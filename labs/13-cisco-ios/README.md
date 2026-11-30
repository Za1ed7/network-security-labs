# Lab 02: Basic Cisco IOS Commands

> **Academic Lab** (University Coursework — Computer Networks & Information Security)  
> **Source Lab:** `Лабораторная работа №2 — «Основные команды операционной системы Cisco IOS»`

## Objective

Study and practice fundamental Cisco IOS CLI commands, including mode navigation, basic router configuration, access password setup, configuration persistence, and system diagnostics.

## Requirements

Complete Task 1 (`Задание 1`) in Cisco Packet Tracer:

1. Deploy a router in the workspace and access its CLI.
2. Explore available commands in User EXEC and Privileged EXEC modes.
3. Configure the router hostname and set access passwords for Privileged EXEC and Console lines.
4. Verify password authentication and save the running configuration to NVRAM.
5. Inspect configuration, interfaces, protocols, flash memory, command history, hardware controllers, and active user sessions.

## Environment

- **Simulator:** Cisco Packet Tracer
- **Device:** `Router-PT` (hostname configured as `Router0`)
- **OS:** Cisco IOS Software, `PT1000 Software (PT1000-I-M), Version 12.2(28), RELEASE SOFTWARE (fc5)`
- **Simulated hardware:** 4 FastEthernet interfaces, 2 low-speed Serial interfaces, 32K NVRAM, 63488K ATA CompactFlash

## Implementation

The evidence documents these 17 academic lab steps:

1. **1.1** Place a `Router-PT` device in the Packet Tracer workspace; it is named `Router0`.
2. **1.2** Open the router CLI, review startup information, and decline the initial configuration dialog with `no`.
3. **1.3** Display available User EXEC commands with `?`.
4. **1.4** Enter Privileged EXEC mode with `enable`.
5. **1.5** Display available Privileged EXEC commands with `?`.
6. **1.6** Enter configuration mode with `config terminal` and set the hostname to `Router0`.
7. **1.7** Set the Privileged EXEC password with `enable password mtuci`.
8. **1.8** Verify Privileged EXEC authentication by entering `enable` and the password `mtuci`.
9. **1.9** Configure Console line 0 with password `cissco`, require login, and return to Privileged EXEC mode.
10. **1.10** Save the running configuration to startup configuration with `copy running-config startup-config`.
11. **1.11** Inspect the running configuration with `show running-config`.
12. **1.12** Inspect routing protocols and global IP routing with `show protocols`.
13. **1.13** Inspect flash contents with `show flash`.
14. **1.14** Inspect command history with `show history`.
15. **1.15** Inspect interfaces with `show interfaces`.
16. **1.16** Inspect hardware controllers with `show controllers`.
17. **1.17** Inspect active user sessions with `show users`.

## Commands & Configuration

### Mode navigation & help

```ios
?
enable
?
```

### Hostname & access control

```ios
config terminal
hostname Router0
enable password mtuci
configure terminal
line console 0
password cissco
login
end
```

### Persistence & diagnostics

```ios
copy running-config startup-config
show running-config
show protocols
show flash
show history
show interfaces
show controllers
show users
```

## Evidence

The screenshots below are the images embedded in the original lab report, extracted in document order. They are linked as evidence for the corresponding steps; no additional screenshots or results have been created.

| Step | Evidence |
|---|---|
| 1.1 | [image1.png](screenshots/image1.png) |
| 1.2 | [image2.png](screenshots/image2.png) |
| 1.3 | [image3.png](screenshots/image3.png) |
| 1.4 | [image4.png](screenshots/image4.png) |
| 1.5 | [image5.png](screenshots/image5.png) |
| 1.6 | [image6.png](screenshots/image6.png) |
| 1.7 | [image7.png](screenshots/image7.png) |
| 1.8 | [image8.png](screenshots/image8.png) |
| 1.9 | [image9.png](screenshots/image9.png) |
| 1.10 | [image10.png](screenshots/image10.png) |
| 1.11 | [image11.png](screenshots/image11.png) |
| 1.12 | [image12.png](screenshots/image12.png) |
| 1.13 | [image13.png](screenshots/image13.png) |
| 1.14 | [image14.png](screenshots/image14.png) |
| 1.15 | [image15.png](screenshots/image15.png) |
| 1.16 | [image16.png](screenshots/image16.png) |
| 1.17 | [image17.png](screenshots/image17.png) |

## Results & Observations

- Privileged EXEC authentication was verified: `Router0>` → `enable` → password `mtuci` → `Router0#`.
- The running configuration was saved to NVRAM; the CLI reported `[OK]` and a configuration size of 735 bytes.
- `show protocols` reported global IP routing enabled. The diagnostics show `FastEthernet0/0`, `FastEthernet1/0`, `FastEthernet4/0`, `FastEthernet5/0`, `Serial2/0`, and `Serial3/0` administratively down.
- `show flash` listed `pt1000-i-mz.122-28.bin`, `sigdef-category.xml`, and `sigdef-default.xml`.
- `show controllers` reported hardware `PQUICC MPC860P` and Promiscuous Mode Disabled.
- `show users` showed the active local console session as `0 con 0`.
- `show running-config` showed `no service password-encryption` and the `enable password mtuci` value in plaintext. `enable secret` and `service password-encryption` are standard hardening practices for production devices; they were not applied in this lab.

## Skills Demonstrated

- Cisco IOS CLI navigation
- Basic router and NVRAM management
- Local Console and Privileged EXEC access-control setup
- IOS system and interface auditing
- Identifying plaintext credential exposure in a configuration

## Notes

This is an academic lab based on university coursework, not professional work experience. The passwords shown are values used in the simulated lab; do not reuse them on real devices.

Before public release, review screenshots and configuration files for personal or university information and sanitize them where needed. The original `.docx` report is kept outside this repository and is not included here.
