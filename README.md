# CCNA Enterprise Network Lab

A fully configured, two-site hierarchical enterprise network built in Cisco Packet Tracer. Covers all major CCNA routing and switching topics in a single, cohesive topology — VLANs, trunking, EtherChannel, OSPF, HSRP, NAT/PAT, DHCP, SSH, and ACLs.

---

## Topology Overview

```
                        ┌──────────────────────────────────────────────┐
                        │                  WAN CORE                     │
   SITE A               │   R4 ──── R1 ──── R2 ──── R3                │               SITE B
   (Left Side)          │   NAT/PAT  10.0.1  10.0.2  10.0.3           │           (Right Side)
                        └──────────────────────────────────────────────┘
         │                                                                                  │
    CoreSW1 (3560)                                                             CoreSW2 + CoreSW3 (3560)
    VLAN10/20/30 SVIs                                                          HSRP VIP 192.168.101.254
    DHCP Server                                                                VLAN101 (Site B users)
    ip routing                                                                 ip routing + EtherChannel
         │                                                                                  │
   DistSW1 ── DistSW2                                                              DistSW3 (2960)
   (2960, EtherChannel)                                                            EtherChannel to Core
         │                                                                                  │
 EdgeSW1  EdgeSW2  EdgeSW3                                                           EdgeSW4 (2960)
    │        │        │                                                                     │
  PC1/3   PC2/4   WebServer                                                              PC5
 VLAN10  VLAN20   VLAN30                                                            192.168.101.30
 (DHCP)  (static) .30.50
```

---

## Technologies Implemented

| Technology | Details |
|---|---|
| **VLANs** | VLAN 10 (users/DHCP), VLAN 20 (users/static), VLAN 30 (servers + management) |
| **VTP** | Two separate domains (Site A and Site B); VTP does not cross routed links |
| **802.1Q Trunking** | All inter-switch links; `switchport trunk encapsulation dot1q` on 3560s |
| **EtherChannel (LACP)** | Port-channel bundles on all distribution/core uplinks; `channel-group X mode active` |
| **Inter-VLAN Routing** | SVIs on 3560 core switches; `ip routing` enabled globally |
| **DHCP** | CoreSW1 serves pool `VLAN10-LEFT` for 192.168.10.21–254 |
| **OSPF Area 0** | Single area across all L3 devices (R1–R4, CoreSW1–3); point-to-point network type on key links |
| **HSRP** | CoreSW3 active (priority 110, preempt), CoreSW2 standby (priority 90), VIP 192.168.101.254 |
| **NAT/PAT** | R4 translates internal 192.168.0.0/16 behind Gi0/0; static port forward port 80 to web server |
| **SSH + ACLs** | SSH on all switches; ACL 20 restricts VTY access to VLAN 20 hosts only |
| **Extended ACL** | ACL 101 on R4 Gi0/0 — permits only web server (192.168.30.50) from outside |
| **Spanning Tree** | PortFast on all access ports |

---

## IP Addressing

### Site A — Left Side

| Device | Interface | IP Address | Purpose |
|---|---|---|---|
| CoreSW1 | Vlan10 | 192.168.10.1 / 24 | VLAN 10 gateway + DHCP server |
| CoreSW1 | Vlan20 | 192.168.20.1 / 24 | VLAN 20 gateway |
| CoreSW1 | Vlan30 | 192.168.30.1 / 24 | VLAN 30 / server gateway |
| CoreSW1 | Gi0/1 | 10.10.10.2 / 30 | Routed uplink to R4 |
| R4 | Gi0/1 | 10.10.10.1 / 30 | NAT inside (toward CoreSW1) |
| R4 | Gi0/0 | 10.0.1.1 / 30 | NAT outside (toward R1) |
| R1 | Gi0/0 | 10.0.1.2 / 30 | Toward R4 |
| R1 | Gi0/1 | 10.0.2.1 / 30 | Toward R2 |
| R2 | Gi0/0 | 10.0.2.2 / 30 | Toward R1 |
| R2 | Gi0/1 | 10.0.3.1 / 30 | Toward R3 |
| R3 | Gi0/0 | 10.0.3.2 / 30 | Toward R2 |
| R3 | Gi0/1 | 10.10.20.1 / 30 | Toward CoreSW3 |
| Web Server | NIC | 192.168.30.50 / 24 | Static, VLAN 30 |
| PC1 | NIC | DHCP (192.168.10.x) | VLAN 10 |
| PC3 | NIC | DHCP (192.168.10.x) | VLAN 10 |
| PC2 | NIC | 192.168.20.20 / 24 | VLAN 20 static |
| PC4 | NIC | 192.168.20.20 / 24 | VLAN 20 static |

### Site B — Right Side

| Device | Interface | IP Address | Purpose |
|---|---|---|---|
| CoreSW3 | Gi0/1 | 10.10.20.2 / 30 | Routed uplink to R3 |
| CoreSW3 | Vlan10 | 192.168.101.2 / 24 | HSRP active SVI |
| CoreSW3 | Vlan30 | 192.168.130.2 / 24 | Site B management gateway |
| CoreSW2 | Vlan10 | 192.168.101.3 / 24 | HSRP standby SVI |
| CoreSW2 | Vlan30 | 192.168.130.3 / 24 | Site B management standby |
| HSRP VIP | Vlan10 | 192.168.101.254 / 24 | Virtual gateway for VLAN 10 hosts |
| DistSW3 | Vlan30 | 192.168.130.13 / 24 | Management |
| EdgeSW4 | Vlan30 | 192.168.130.24 / 24 | Management |
| PC5 | NIC | 192.168.101.30 / 24 | VLAN 10 static, GW 192.168.101.254 |

---

## Key Configurations

### OSPF (all L3 devices)
```
router ospf 1
 network 10.0.0.0 0.0.255.255 area 0
 network 192.168.x.x 0.0.0.255 area 0

! Point-to-point on routed inter-device links (no DR/BDR election)
interface GigabitEthernet0/1
 ip ospf network point-to-point
```

### HSRP (CoreSW3 — Active)
```
interface Vlan10
 ip address 192.168.101.2 255.255.255.0
 standby 1 ip 192.168.101.254
 standby 1 priority 110
 standby 1 preempt
```

### HSRP (CoreSW2 — Standby)
```
interface Vlan10
 ip address 192.168.101.3 255.255.255.0
 standby 1 ip 192.168.101.254
 standby 1 priority 90
```

### EtherChannel (LACP)
```
interface range FastEthernet0/1-2
 switchport trunk encapsulation dot1q
 switchport mode trunk
 channel-group 1 mode active

interface Port-channel1
 switchport trunk encapsulation dot1q
 switchport mode trunk
```

### NAT/PAT (R4)
```
access-list 1 permit 192.168.0.0 0.0.255.255

interface GigabitEthernet0/0
 ip nat outside

interface GigabitEthernet0/1
 ip nat inside

ip nat inside source list 1 interface GigabitEthernet0/0 overload
ip nat inside source static tcp 192.168.30.50 80 10.0.1.1 80
```

### Outside Access Restriction (R4)
```
! Only the web server is reachable from outside
access-list 101 permit ip any host 192.168.30.50
access-list 101 deny ip any 192.168.0.0 0.0.255.255
access-list 101 permit ip any any

interface GigabitEthernet0/0
 ip access-group 101 in
```

### SSH + VTY ACL (all switches)
```
ip domain-name lab.local
ip ssh version 2
username admin privilege 15 secret <password>

access-list 20 permit 192.168.20.0 0.0.0.255

line vty 0 15
 login local
 transport input ssh
 access-class 20 in
```

### DHCP (CoreSW1)
```
ip dhcp excluded-address 192.168.10.1 192.168.10.20

ip dhcp pool VLAN10-LEFT
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
 dns-server 8.8.8.8
```

---

## Troubleshooting Documented

Five independent issues were discovered and resolved during this lab. Full root cause analysis is in [`docs/troubleshooting-report.md`](docs/troubleshooting-report.md).

| # | Issue | Root Cause | Fix |
|---|---|---|---|
| 1 | Site A/B unreachable from each other | VLAN 10 subnet duplicated across routed boundary | Re-numbered Site B to 192.168.101.0/24 |
| 2 | OSPF FULL adjacency but zero routes | Network-type mismatch (broadcast vs. point-to-point) | Applied `ip ospf network point-to-point` on both ends |
| 3 | Transit traffic silently dropped on CoreSW3 and CoreSW1 | `%IPv4 CEF not running` — forwarding engine inactive | Reapplied SDM template + reloaded both switches |
| 4 | Site B switches could not reach management VLAN | VLAN 30 had no L3 gateway on Site B | Created 192.168.130.0/24 with SVIs on CoreSW2/CoreSW3 |
| 5 | PC5 still failing after all switch fixes | Default gateway typo (.245 instead of .254) | Corrected PC5 gateway to 192.168.101.254 |

---

## Files

```
ccna-enterprise-lab/
├── CCNA-LAB.pkt                        # Cisco Packet Tracer topology
├── README.md                           # This file
├── docs/
│   ├── troubleshooting-report.md       # Root cause analysis for all 5 issues
│   └── addressing-table.md             # Full IP addressing reference
└── configs/
    └── README.md                       # How to export and back up device configs
```

---

## How to Open

1. Install [Cisco Packet Tracer](https://www.netacad.com/courses/packet-tracer) (free with a NetAcad account)
2. Open `CCNA-LAB.pkt`
3. All device configurations are pre-loaded — use the CLI tab on any device to inspect or modify

---

## CCNA Exam Topics Covered

- 2.0 Network Access — VLANs, trunking, EtherChannel, STP PortFast
- 3.0 IP Connectivity — OSPF single area, static vs. dynamic routing, SVIs
- 4.0 IP Services — DHCP, NAT/PAT, NTP (implied), SSH
- 5.0 Security Fundamentals — Standard and extended ACLs, SSH hardening, VTY restrictions
