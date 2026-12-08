# Access policy

Extended ACLs are applied **inbound** on the staff and guest subinterfaces on Router 1 (`Gi0/0.10` and `Gi0/0.20`). Full ACLs are in [`../configs/router1-2911.txt`](../configs/router1-2911.txt).

## Policy table

| Source | Allowed | Blocked |
|---|---|---|
| Staff (192.168.10.0/24) | Server web page (HTTP to 172.16.1.10:80), pings to the server | Management network, all other server traffic |
| Guest (192.168.20.0/24) | Pings to its gateway (192.168.20.1) | Staff, Management, and Server networks |
| Management (192.168.30.0/24) | Everything | Nothing |

## Staff — `STAFF-IN`

```
permit tcp 192.168.10.0 0.0.0.255 host 172.16.1.10 eq 80
permit icmp 192.168.10.0 0.0.0.255 host 172.16.1.10 echo
permit icmp 192.168.10.0 0.0.0.255 192.168.30.0 0.0.0.255 echo-reply
deny ip 192.168.10.0 0.0.0.255 192.168.30.0 0.0.0.255
! implicit deny — blocks all other traffic
```

## Guest — `GUEST-IN`

```
permit icmp 192.168.20.0 0.0.0.255 host 192.168.20.1 echo
permit icmp 192.168.20.0 0.0.0.255 192.168.30.0 0.0.0.255 echo-reply
deny ip 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255
deny ip 192.168.20.0 0.0.0.255 192.168.30.0 0.0.0.255
deny ip 192.168.20.0 0.0.0.255 172.16.1.0 0.0.0.255
! implicit deny — blocks all other traffic
```

## Why the echo-reply line is there

ACLs do not track conversations. Each staff and guest list therefore also permits echo-replies returning to the management network.

Without that line, the management PC could not ping staff or guest PCs, even though management is unrestricted — because the reply packet is checked inbound on the staff/guest subinterface as it leaves that PC toward the router.

## SSH policy

Separate from the traffic ACLs above, SSH is limited with a standard ACL on the VTY lines of all three devices:

```
ip access-list standard SSH-ALLOW
 permit 192.168.30.0 0.0.0.255
 deny   any log
!
line vty 0 4
 transport input ssh
 access-class SSH-ALLOW in
```

Result: only the management network can log in, and only over SSHv2. Telnet is disabled.
