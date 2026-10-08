# PacketFence Configuration

## Roles

Path:

```text
Configuration
  -> Policies and Access Control
  -> Roles
```

Example roles: `Staff`, `Privileged-Staff`, `Students-9` through `Students-13`, `IoT`, `Guest`, `Voice`, `REJECT`.

The tested roles use:

```text
Max nodes per user = 0
```

## Realms

Path:

```text
Configuration
  -> Policies and Access Control
  -> Domains
  -> Realms
```

### DEFAULT

```text
EAP = Jumpcloud-TTLS
```

### NULL

```text
RADIUS AUTH = Jumpcloud-Radius
Type = Keyed Balance
Authorize from PacketFence = Enabled
RADIUS ACCT = not configured
Accounting Type = Load Balance
```

### Jumpcloud

```text
RADIUS AUTH = Jumpcloud-Radius
Type = Keyed Balance
Authorize from PacketFence = Enabled
RADIUS ACCT = not configured
Accounting Type = Load Balance
```

## JumpCloud RADIUS Source

```text
Name: Jumpcloud-Radius
Host: <JUMPCLOUD_RADIUS_HOST>
Port: 1812
Secret: <RADIUS_SHARED_SECRET>
Timeout: 1
Monitor: Enabled
Use Connector: Enabled
Options: type = auth+acct
```

## JumpCloud LDAP Source

```text
Name: Jumpcloud
Host: <JUMPCLOUD_LDAP_HOST>
Port: 636
Encryption: SSL
SSL Verify Mode: none
Dead duration: 60
Connection timeout: 1
Request timeout: 5
Response timeout: 10
Scope: Subtree
Username Attribute: uid
Email Attribute: mail
Cache match: Enabled
Monitor: Enabled
Shuffle: Disabled
Use Connector: Enabled
```

Base DN:

```text
ou=Users,o=<JUMPCLOUD_ORG_ID>,dc=jumpcloud,dc=com
```

Bind DN:

```text
uid=<LDAP_BIND_USER>,ou=Users,o=<JUMPCLOUD_ORG_ID>,dc=jumpcloud,dc=com
```

## EAP Profiles

### default

```text
Default EAP Type: PEAP
Expires: 60
Types: GTC, MD5, MSCHAPv2, PEAP, TLS, TTLS
TLS Profile: tls-common
TTLS Profile: tls-common
PEAP Profile: tls-common
Fast Profile: default
```

### Jumpcloud-TTLS

```text
Default EAP Type: TTLS
Expires: 60
Types: TTLS, MD5, MSCHAPv2, PEAP
TLS Profile: tls-common
TTLS Profile: tls-common
PEAP Profile: tls-common
Fast Profile: default
```

## Connection Profiles

### Wireless

```text
Profile: Jumpcloud-BYOD
Filter: SSID = <WIRELESS_SSID>
Source: Jumpcloud
Automatically register devices: Enabled
Dot1x recompute role from portal: Enabled
MAC Auth recompute role from portal: Disabled
VLAN pool technique: username_hash
```

### Wired

```text
Profile: Jumpcloud_Wired
Filter: Connection Type = Ethernet-EAP
Source: Jumpcloud
Automatically register devices: Enabled
Dot1x recompute role from portal: Enabled
MAC Auth recompute role from portal: Disabled
VLAN pool technique: username_hash
```

## MAB Filter

```ini
[Unifi-MAC-Auth-Local]
scopes=packetfence.authorize
status=enabled
top_op=and
description=Keep UniFi MAC authentication local to PacketFence
merge_answer=yes
condition=node_info.category == "IoT"
answer.0=control:Proxy-To-Realm = local
answer.1=request:Realm = local
```
