# IP Addressing Table

## WAN Links

| Link | Network | Device A | IP A | Device B | IP B |
|---|---|---|---|---|---|
| R4 ↔ R1 | 10.0.1.0/30 | R4 Gi0/0 | 10.0.1.1 | R1 Gi0/0 | 10.0.1.2 |
| R1 ↔ R2 | 10.0.2.0/30 | R1 Gi0/1 | 10.0.2.1 | R2 Gi0/0 | 10.0.2.2 |
| R2 ↔ R3 | 10.0.3.0/30 | R2 Gi0/1 | 10.0.3.1 | R3 Gi0/0 | 10.0.3.2 |
| CoreSW1 ↔ R4 | 10.10.10.0/30 | CoreSW1 Gi0/1 | 10.10.10.2 | R4 Gi0/1 | 10.10.10.1 |
| CoreSW3 ↔ R3 | 10.10.20.0/30 | CoreSW3 Gi0/1 | 10.10.20.2 | R3 Gi0/1 | 10.10.20.1 |

## Site A — VLAN SVIs

| VLAN | Name | Subnet | Gateway (CoreSW1) | Purpose |
|---|---|---|---|---|
| 10 | USERS-DHCP | 192.168.10.0/24 | 192.168.10.1 | PC1, PC3 — DHCP |
| 20 | USERS-STATIC | 192.168.20.0/24 | 192.168.20.1 | PC2, PC4 — static |
| 30 | SERVERS | 192.168.30.0/24 | 192.168.30.1 | Web server, switch management |

## Site B — VLAN SVIs

| VLAN | Name | Subnet | VIP (HSRP) | CoreSW3 | CoreSW2 | Purpose |
|---|---|---|---|---|---|---|
| 10 | USERS-DHCP | 192.168.101.0/24 | 192.168.101.254 | 192.168.101.2 | 192.168.101.3 | PC5 |
| 30 | MGMT | 192.168.130.0/24 | — | 192.168.130.2 | 192.168.130.3 | Switch management |

## End Hosts

| Host | VLAN | IP | Mask | Gateway | Method |
|---|---|---|---|---|---|
| PC1 | 10 | DHCP | 255.255.255.0 | 192.168.10.1 | DHCP |
| PC3 | 10 | DHCP | 255.255.255.0 | 192.168.10.1 | DHCP |
| PC2 | 20 | 192.168.20.20 | 255.255.255.0 | 192.168.20.1 | Static |
| PC4 | 20 | 192.168.20.20 | 255.255.255.0 | 192.168.20.1 | Static |
| Web Server | 30 | 192.168.30.50 | 255.255.255.0 | 192.168.30.1 | Static |
| PC5 | 10 (Site B) | 192.168.101.30 | 255.255.255.0 | 192.168.101.254 | Static |

## Switch Management IPs

| Switch | VLAN | IP | Default Gateway |
|---|---|---|---|
| CoreSW1 | 30 | 192.168.30.x | — (L3 switch, no default-gateway needed) |
| CoreSW2 | 30 | 192.168.130.3 | — (L3 switch) |
| CoreSW3 | 30 | 192.168.130.2 | — (L3 switch) |
| DistSW1 | 30 | 192.168.30.x | 192.168.30.1 |
| DistSW2 | 30 | 192.168.30.x | 192.168.30.1 |
| DistSW3 | 30 | 192.168.130.13 | 192.168.130.2 |
| EdgeSW1 | 30 | 192.168.30.x | 192.168.30.1 |
| EdgeSW2 | 30 | 192.168.30.x | 192.168.30.1 |
| EdgeSW3 | 30 | 192.168.30.x | 192.168.30.1 |
| EdgeSW4 | 30 | 192.168.130.24 | 192.168.130.2 |

## NAT Translation (R4)

| Type | Protocol | Outside (Public) | Inside (Real) |
|---|---|---|---|
| PAT Overload | All | 10.0.1.1 (dynamic) | 192.168.0.0/16 |
| Static Port Forward | TCP | 10.0.1.1:80 | 192.168.30.50:80 |

## OSPF Router IDs

| Device | Router ID |
|---|---|
| R1 | 10.0.2.1 |
| R2 | 10.0.2.2 |
| R3 | 10.0.3.2 |
| R4 | 10.10.10.1 |
| CoreSW1 | 192.168.10.1 |
| CoreSW2 | 192.168.101.3 |
| CoreSW3 | 192.168.101.2 |
