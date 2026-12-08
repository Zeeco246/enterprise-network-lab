# Verification

Run these after applying the configs in `configs/` and setting the PC/server IPs from the addressing table in the README.

## Connectivity tests

| # | Test | Expected result |
|---|---|---|
| 1 | Staff PC pings server (172.16.1.10) | Succeeds |
| 2 | Staff PC opens the server web page | Page loads |
| 3 | Staff PC pings management PC (192.168.30.10) | Blocked |
| 4 | Guest PC pings Staff (192.168.10.10), Management (192.168.30.10), or server (172.16.1.10) | Blocked |
| 5 | Management PC pings Staff, Guest, and server | Succeeds |
| 6 | Management SSH to R1, R2, and Switch 1 | Succeeds |
| 7 | Staff or Guest attempts SSH to a router | Refused |

## Show commands

### Switch 1

```
show vlan brief
show interfaces trunk
show ip interface brief
show ip ssh
```

Check: VLANs 10, 20, 30 exist, Gi0/1 is trunking all three, Vlan30 is up at 192.168.30.2.

### Router 1

```
show ip ospf neighbor
show ip route
show access-lists
show ip ssh
```

Check:
- `show ip ospf neighbor` — Router 2 (10.0.0.2) in **FULL** state
- `show ip route` — learned route to **172.16.1.0/24** via OSPF
- `show access-lists` — deny match counters increase after blocked pings from Staff / Guest

### Router 2

```
show ip ospf neighbor
show ip route
```

Check:
- `show ip ospf neighbor` — Router 1 (10.0.0.1) in **FULL** state
- `show ip route` — learned routes to 192.168.10.0/24, 192.168.20.0/24, and 192.168.30.0/24 via OSPF
