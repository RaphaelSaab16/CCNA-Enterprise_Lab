# Troubleshooting Report — PC5 to Web Server Connectivity

**Issue:** PC5 (Site B, 192.168.101.30) could not ping the web server (Site A, 192.168.30.50)  
**Outcome:** Resolved — 5 independent root causes identified and fixed

---

## Issue 1: Duplicate Subnet Across Both Sites

### Symptom
CoreSW1 could reach the web server locally. PC5 could ping its own gateway. But anything crossing the WAN failed silently — no "unreachable," just timeouts.

### Root Cause
Site A's VLAN 10 (192.168.10.0/24, gateway on CoreSW1) and Site B's VLAN 10 (also 192.168.10.0/24, HSRP pair on CoreSW2/CoreSW3) used the **identical subnet**. When CoreSW1 received a reply destined for a Site B address, it believed that address was on its own local segment and tried to ARP locally instead of routing it back across the WAN — silently dropping every return packet.

### Fix
Re-numbered Site B's VLAN 10 to a separate, non-overlapping subnet:

```
! CoreSW3 and CoreSW2 — new SVI addressing
interface Vlan10
 ip address 192.168.101.2 255.255.255.0   ! (CoreSW3)
 ip address 192.168.101.3 255.255.255.0   ! (CoreSW2)
 standby 1 ip 192.168.101.254

! OSPF updated
router ospf 1
 no network 192.168.10.0 0.0.0.255 area 0
 network 192.168.101.0 0.0.0.255 area 0

! PC5 re-addressed
IP: 192.168.101.30 / 255.255.255.0
Gateway: 192.168.101.254
```

### Lesson
A single IP subnet cannot span two physically separate, routed segments. Each side of a routed boundary must use a distinct, non-overlapping address range.

---

## Issue 2: OSPF Network-Type Mismatch

### Symptom
After fixing the IP overlap, OSPF neighbors showed `FULL` state on both CoreSW3 and R3 — but the routing table contained zero OSPF-learned routes.

### Root Cause
CoreSW3's Gi0/1 (toward R3) had been set to `ip ospf network point-to-point`, while R3's matching interface remained on the default `broadcast` type. The two ends disagreed on the link type: one tried to skip DR/BDR election, the other expected it. The adjacency reached FULL through the Hellos, but link-state synchronization failed — so no routes were actually installed.

### Fix
Applied the same network type to **both** sides of the link:

```
! Both CoreSW3 Gi0/1 AND R3 Gi0/1
interface GigabitEthernet0/1
 ip ospf network point-to-point
```

### Lesson
OSPF network type must match on both sides of a link. A mismatch can produce a FULL adjacency while still preventing route exchange — one of OSPF's more misleading failure modes.

---

## Issue 3: CEF Not Running on CoreSW3 and CoreSW1

### Symptom
Even with correct OSPF routes on every device, transit traffic (packets arriving on one interface needing to exit another) was silently dropped on CoreSW3 and CoreSW1. Self-originated pings from those switches worked. Local ARP-resolved delivery worked. But any relayed packet disappeared.

### Diagnosis
```
Core-switch-3# show adjacency
%IPv4 CEF not running
```

Cisco Express Forwarding (CEF) is the forwarding engine that moves packets between interfaces on a multilayer switch. Its absence meant the control plane (OSPF, direct pings) functioned normally, while the data plane (actual transit forwarding between interfaces) did not. The same error appeared on CoreSW1.

### Fix
Forced a full re-initialization of the hardware forwarding resources via SDM template reapplication:

```
enable
configure terminal
sdm prefer desktop default
end
write memory
reload
```
Applied identically to both CoreSW3 and CoreSW1.

### Verification
After reload, `show adjacency` returned populated entries instead of the error:
```
Protocol  Interface          Address
IP        GigabitEthernet0/1 10.10.20.1
IP        Vlan10             192.168.101.3
IP        Vlan10             192.168.101.254
```

### Lesson
On multilayer switches, the control plane (OSPF adjacency, routing table) and the data plane (CEF, forwarding table) are separate systems. A healthy routing table does not guarantee working packet forwarding. `show adjacency` and `%IPv4 CEF not running` are the specific diagnostic indicators for this class of failure.

---

## Issue 4: Site B Management VLAN Had No Gateway

### Symptom
Site B's own switches (DistSW3, EdgeSW4) could not ping CoreSW2 or CoreSW3 — a purely intra-site failure with no relation to the cross-site path.

### Root Cause
Every switch was assigned a management IP in `192.168.30.0/24` (VLAN 30). But the only Layer 3 gateway for that subnet existed on CoreSW1, on the far side of the WAN. CoreSW2 and CoreSW3 had no VLAN 30 SVI at all — so Site B's management traffic had nowhere to go locally. The same class of problem as Issue 1: a single subnet stretched across a routed boundary.

### Fix
Created a dedicated Site B management subnet with local gateways:

```
! CoreSW3
interface Vlan30
 ip address 192.168.130.2 255.255.255.0
 no shutdown
router ospf 1
 network 192.168.130.0 0.0.0.255 area 0

! CoreSW2
interface Vlan30
 ip address 192.168.130.3 255.255.255.0
 no shutdown
router ospf 1
 network 192.168.130.0 0.0.0.255 area 0

! DistSW3
interface Vlan30
 ip address 192.168.130.13 255.255.255.0
ip default-gateway 192.168.130.2

! EdgeSW4
interface Vlan30
 ip address 192.168.130.24 255.255.255.0
ip default-gateway 192.168.130.2
```

### Lesson
Management VLANs need a local gateway on every site. Do not extend a single management subnet across a routed WAN boundary — give each site its own non-overlapping management range.

---

## Issue 5: PC5 Default Gateway Typo

### Symptom
After all four switch-level issues above were resolved, PC5 still could not reach the web server. Pinging the gateway IP directly (192.168.101.254) always succeeded. Pinging anything on a remote subnet always timed out.

### Root Cause
PC5's configured default gateway was `192.168.101.245` — a digit transposition of the correct HSRP VIP `192.168.101.254`. Nothing exists at `.245`, so PC5 had no usable path to any subnet other than its own. The direct gateway ping succeeded because same-subnet ARP resolution ignores the configured default gateway entirely — masking the typo throughout the entire troubleshooting session.

### Fix
Corrected via Desktop → IP Configuration on PC5:
```
Default Gateway: 192.168.101.254
```

### Lesson
A misconfigured default gateway produces the exact same symptom as a routing failure: the host can reach same-subnet neighbors but nothing beyond. Always verify `ipconfig` (Windows) or `ip route` (Linux) character-by-character before diving into switch and router troubleshooting.

---

## Timeline Summary

| Stage | Status |
|---|---|
| Duplicate subnet identified and renumbered | Fixed |
| OSPF network-type mismatch corrected | Fixed |
| CEF re-initialized on CoreSW3 | Fixed |
| CEF re-initialized on CoreSW1 | Fixed |
| Site B management VLAN re-addressed | Fixed |
| PC5 gateway typo corrected | Fixed |
| PC5 → 192.168.30.50 ping successful | ✅ Resolved |
| Outside access restricted to web server only (ACL 101) | ✅ Complete |
