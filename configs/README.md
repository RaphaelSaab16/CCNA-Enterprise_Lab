# Device Configurations

This directory is for saving running configurations exported from each device in the lab.

## How to Export a Config from Packet Tracer

1. Click the device in the topology
2. Go to the **CLI** tab
3. Run:
   ```
   enable
   show running-config
   ```
4. Copy the output and save it as `<device-name>.txt` in this folder

## Suggested Files

| File | Device |
|---|---|
| `CoreSW1.txt` | Core Switch 1 (Site A) |
| `CoreSW2.txt` | Core Switch 2 (Site B, HSRP standby) |
| `CoreSW3.txt` | Core Switch 3 (Site B, HSRP active) |
| `R1.txt` | Router 1 |
| `R2.txt` | Router 2 |
| `R3.txt` | Router 3 |
| `R4.txt` | Router 4 (NAT gateway) |

## Key Commands for Verification

```
! Routing
show ip route
show ip ospf neighbor
show ip ospf interface brief

! Switching
show vlan brief
show interfaces trunk
show etherchannel summary
show spanning-tree

! HSRP
show standby brief

! NAT
show ip nat translations
show ip nat statistics

! ACLs
show access-lists
show ip interface <interface>

! CEF / Forwarding (multilayer switches)
show adjacency
show sdm prefer
```
