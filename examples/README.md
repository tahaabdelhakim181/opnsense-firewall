# Illustrative traffic policy

Logical policy summary, not an original configuration export.

```text
Admin → firewall: TCP 22/443
LAN → designated DNS: TCP/UDP 53
LAN → public web: TCP 80/443
LAN → production application: TCP 8080
WAN → public web: TCP 443 via NAT
LAN → proxy: TCP 3128
```
