# Enterprise Network Lab — Segmented Branch Network

**Cisco Packet Tracer | VLANs | Router-on-a-Stick | OSPF | Extended ACLs | SSHv2**

A small enterprise branch network built from scratch in Cisco Packet Tracer: three segmented user networks, dynamic routing between sites, and traffic filtering — with remote access locked down to SSH from the management network only.

## What this lab does

- Splits staff, guest, and management users onto separate VLANs
- Routes between VLANs with router-on-a-stick on Router 1
- Connects Router 1 to Router 2 and the server network with OSPF Area 0
- Filters traffic with extended ACLs on the staff and guest subinterfaces
- Allows device logins only over SSHv2, only from the management network

## Topology

```
Staff PC ──┐
           │ Fa0/1  VLAN 10
Guest PC ──┼─ Switch 1 (2960) ── Gi0/1 trunk ── Router 1 (2911) ── Gi0/1 ── Router 2 (2911) ── Server
           │ Fa0/2  VLAN 20                         Gi0/0 ROAS         10.0.0.0/30          Gi0/1
Mgmt PC ───┘ Fa0/3  VLAN 30                                                              172.16.1.10
```

```mermaid
flowchart LR
    Staff[Staff PC<br/>192.168.10.10] --> SW1[Switch 1<br/>2960]
    Guest[Guest PC<br/>192.168.20.10] --> SW1
    Mgmt[Management PC<br/>192.168.30.10] --> SW1
    SW1 -->|Gi0/1 Trunk<br/>VLANs 10, 20, 30| R1[Router 1<br/>2911]
    R1 -->|Gi0/1<br/>10.0.0.0/30| R2[Router 2<br/>2911]
    R2 --> Server[Server<br/>172.16.1.10]
```

Devices: 2× Cisco 2911 routers, 1× Cisco 2960 switch, 3× PCs, 1× server.

Full cabling is in [`docs/topology.md`](docs/topology.md).

## Addressing plan

| Network | VLAN | Subnet | Gateway | Hosts |
|---|---|---|---|---|
| Staff | 10 | 192.168.10.0/24 | 192.168.10.1 | Staff PC — .10 |
| Guest | 20 | 192.168.20.0/24 | 192.168.20.1 | Guest PC — .10 |
| Management | 30 | 192.168.30.0/24 | 192.168.30.1 | Mgmt PC — .10, Switch 1 — .2 |
| Router link | — | 10.0.0.0/30 | R1 — .1, R2 — .2 | — |
| Server | — | 172.16.1.0/24 | 172.16.1.1 (R2) | Server — .10 |

## How it was built

### 1. Segmentation — VLANs on Switch 1
VLANs 10, 20, and 30 on Switch 1, one access port per PC, and a trunk carrying all three VLANs to Router 1.

- Fa0/1 → VLAN 10 (Staff)
- Fa0/2 → VLAN 20 (Guest)
- Fa0/3 → VLAN 30 (Management)
- Gi0/1 → Trunk to Router 1

### 2. Inter-VLAN routing — Router-on-a-Stick
One physical port on Router 1 (Gi0/0) split into three subinterfaces, each the gateway for one VLAN:

- Gi0/0.10 — 192.168.10.1
- Gi0/0.20 — 192.168.20.1
- Gi0/0.30 — 192.168.30.1

### 3. Dynamic routing — OSPF Area 0
OSPF between Router 1 and Router 2, with passive interfaces facing the PCs.

Router 1 learns `172.16.1.0/24` via OSPF. Router 2 learns the three `192.168.x.0/24` networks the same way.

### 4. Traffic filtering — Extended ACLs
Extended ACLs applied **inbound** on the staff and guest subinterfaces on Router 1. See [`docs/access-policy.md`](docs/access-policy.md) for the full policy.

| Source | Allowed | Blocked |
|---|---|---|
| Staff | Server web page (HTTP), pings to the server | Management network, all other server traffic |
| Guest | Pings to its gateway | Staff, Management, and Server networks |
| Management | Everything | Nothing |

### 5. Secure remote access — SSHv2 only
SSH version 2 on all three network devices, with local usernames and encrypted passwords, limited to the management network (`192.168.30.0/24`) via an access-class on the VTY lines. Telnet is disabled — `transport input ssh` only.

## Files in this repo

```
.
├── README.md
├── configs/
│   ├── switch1-2960.txt
│   ├── router1-2911.txt
│   └── router2-2911.txt
└── docs/
    ├── topology.md
    ├── access-policy.md
    └── verification.md
```

## Verification — what was tested

| Test | Expected result |
|---|---|
| Staff pings server (172.16.1.10) | Succeeds |
| Staff opens server web page | Page loads |
| Staff pings management PC | Blocked |
| Guest pings Staff, Management, or server | Blocked |
| Management pings Staff, Guest, and server | Succeeds |
| Management SSH to R1, R2, and Switch 1 | Succeeds |
| Staff / Guest SSH to a router | Refused |
| `show ip ospf neighbor` on R1 | R2 in FULL state |
| `show ip route` on R1 | Learned route to 172.16.1.0/24 |
| `show access-lists` on R1 | Deny match counters increase |

Full commands and expected output are in [`docs/verification.md`](docs/verification.md).

## How to run it

1. Open Cisco Packet Tracer
2. Recreate the topology in [`docs/topology.md`](docs/topology.md)
3. Apply the configs in `configs/` in order: Switch 1, Router 1, Router 2
4. Set PC/server IPs from the addressing table above
5. Run the tests in [`docs/verification.md`](docs/verification.md)

## Skills demonstrated

- Switching and VLAN design
- Inter-VLAN routing with router-on-a-stick
- Dynamic routing with OSPF
- Traffic filtering with extended ACLs
- Network device hardening with SSHv2
- Systematic verification and troubleshooting
