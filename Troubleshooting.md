# Troubleshooting

## Recommended Order

```text
1. Did UniFi send the RADIUS request?
2. Did PacketFence receive it?
3. Which connection profile matched?
4. Which EAP profile was selected?
5. Which realm did PacketFence select?
6. Was the request local or proxied?
7. Did JumpCloud RADIUS authenticate the user?
8. Did JumpCloud LDAP return the expected membership?
9. Which PacketFence rule matched?
10. Which role was assigned?
11. Which VLAN attributes were returned?
12. Did UniFi apply the VLAN?
13. Did the endpoint receive DHCP and usable connectivity?
```

## Useful Commands

```bash
systemctl status packetfence-radiusd-auth --no-pager -l
systemctl status packetfence-pfperl-api --no-pager -l
systemctl status packetfence-api-frontend --no-pager -l
timedatectl
date
grep -n '^timezone' /usr/local/pf/conf/pf.conf
tcpdump -ni any -s0 'udp port 1812 or udp port 1813'
grep -n -A8 -B2 '^realm ' /usr/local/pf/raddb/proxy.conf.inc
cat /usr/local/pf/conf/radius_filters.conf
```

## RADIUS Audit Timestamp Bug

PacketFence 15 was observed serializing a local database timestamp with a UTC `Z` suffix without converting the value first.

After applying the local workaround, restart both:

```bash
systemctl restart packetfence-pfperl-api
systemctl restart packetfence-api-frontend
```
