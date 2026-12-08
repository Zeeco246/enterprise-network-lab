# Access policy

Extended ACLs are applied **inbound** on the staff and guest subinterfaces on Router 1 (`Gi0/0.10` and `Gi0/0.20`).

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
```

## Guest — `GUEST-IN`

```
permit icmp 192.168.20.0 0.0.0.255 host 192.168.20.1 echo
permit icmp 192.168.20.0 0.0.0.255 192.168.30.0 0.0.0.255 echo-reply
deny ip 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255
deny ip 192.168.20.0 0.0.0.255 192.168.30.0 0.0.0.255
deny ip 192.168.20.0 0.0.0.255 172.16.1.0 0.0.0.255
```

## SSH policy

```
ip access-list standard SSH-ALLOW
 permit 192.168.30.0 0.0.0.255
 deny   any log
line vty 0 4
 transport input ssh
 access-class SSH-ALLOW in
```
