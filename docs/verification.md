# Verification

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

### Router 1

```
show ip ospf neighbor
show ip route
show access-lists
show ip ssh
```

### Router 2

```
show ip ospf neighbor
show ip route
```
