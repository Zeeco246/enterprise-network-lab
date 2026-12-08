# Troubleshooting notes

Two real issues hit during the build, and how they were fixed.

## 1. SSH key size prompt

**Symptom:** Packet Tracer asked for the key size as a separate prompt instead of accepting it on the command line.

**Fix:** Entering `2048` at the prompt generated the key.

```text
crypto key generate rsa
! Packet Tracer prompts: "How many bits in the modulus [512]:"
! Enter: 2048
```

This applies to Router 1, Router 2, and Switch 1 — all three need an RSA key before SSHv2 will work.

## 2. Switch management address — SSH timed out

**Symptom:** SSH to Switch 1 timed out, even though the VLAN 30 address (192.168.30.2) was configured.

**Cause:** The management SVI on VLAN 30 was not enabled. The `no shutdown` command only works in interface configuration mode.

**Fix:** Enter interface configuration mode first, then enable it:

```text
SW1(config)# interface Vlan30
SW1(config-if)# ip address 192.168.30.2 255.255.255.0
SW1(config-if)# no shutdown
```

Also confirm the default gateway is set, or the switch cannot be reached from other networks:

```text
SW1(config)# ip default-gateway 192.168.30.1
```

**Lesson:** On a switch, `show ip interface brief` is the quick check — if Vlan30 shows `administratively down`, the SVI was never enabled.
