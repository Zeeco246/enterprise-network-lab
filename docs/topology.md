# Topology

## Diagram

```
Staff PC ──┐
           │ Fa0/1  VLAN 10
Guest PC ──┼─ Switch 1 (2960) ── Gi0/1 trunk ── Router 1 (2911) ── Gi0/1 ── Router 2 (2911) ── Server
           │ Fa0/2  VLAN 20                         Gi0/0 ROAS         10.0.0.0/30          Gi0/1
Mgmt PC ───┘ Fa0/3  VLAN 30                                                              172.16.1.10
```

## Devices

| Device | Model | Role |
|---|---|---|
| Router 1 | Cisco 2911 | Inter-VLAN routing (ROAS), OSPF, ACLs, SSH |
| Router 2 | Cisco 2911 | Server gateway, OSPF, SSH |
| Switch 1 | Cisco 2960 | VLANs 10 / 20 / 30, trunk to R1, SSH |
| Staff PC | — | 192.168.10.10 /24, gateway 192.168.10.1 |
| Guest PC | — | 192.168.20.10 /24, gateway 192.168.20.1 |
| Management PC | — | 192.168.30.10 /24, gateway 192.168.30.1 |
| Server | — | 172.16.1.10 /24, gateway 172.16.1.1 |

## Cabling

| From | To | Cable |
|---|---|---|
| Staff PC | Switch 1, FastEthernet 0/1 | Straight-through |
| Guest PC | Switch 1, FastEthernet 0/2 | Straight-through |
| Management PC | Switch 1, FastEthernet 0/3 | Straight-through |
| Switch 1, GigabitEthernet 0/1 | Router 1, GigabitEthernet 0/0 | Straight-through |
| Router 1, GigabitEthernet 0/1 | Router 2, GigabitEthernet 0/0 | Cross-over |
| Router 2, GigabitEthernet 0/1 | Server | Cross-over |

## Addressing plan

| Network | VLAN | Subnet | Gateway |
|---|---|---|---|
| Staff | 10 | 192.168.10.0/24 | 192.168.10.1 |
| Guest | 20 | 192.168.20.0/24 | 192.168.20.1 |
| Management | 30 | 192.168.30.0/24 | 192.168.30.1 |
| Link between routers | — | 10.0.0.0/30 | R1 .1, R2 .2 |
| Server | — | 172.16.1.0/24 | R2 .1, server .10 |

Each PC uses address .10 in its own network. Switch 1 is managed at 192.168.30.2 on the management network.
