# PacketFence Configuration

## Roles

![PacketFence roles](https://raw.githubusercontent.com/magnumit-nz/pf_unifi/main/docs/images/roles.png)

Path:

```text
Configuration
  -> Policies and Access Control
  -> Roles
```

Example roles:

- `Staff`
- `Privileged-Staff`
- `Students-9` through `Students-13`
- `UVC`
- `Guest`
- `Voice`
- `REJECT`

The tested roles use:

```text
Max nodes per user = 0
```

---

## Realms

Path:

```text
Configuration
  -> Policies and Access Control
  -> Domains
  -> Realms
```

### DEFAULT Realm

![PacketFence DEFAULT realm](https://raw.githubusercontent.com/magnumit-nz/pf_unifi/main/docs/images/realm-default.png)

```text
EAP = Jumpcloud-TTLS
```

### NULL Realm

![PacketFence NULL realm](https://raw.githubusercontent.com/magnumit-nz/pf_unifi/main/docs/images/realm-null.png)

```text
RADIUS AUTH = Jumpcloud-Radius
Type = Keyed Balance
Authorize from PacketFence = Enabled
RADIUS ACCT = not configured
Accounting Type = Load Balance
```

### Jumpcloud Realm

![PacketFence Jumpcloud realm](https://raw.githubusercontent.com/magnumit-nz/pf_unifi/main/docs/images/realm-jumpcloud.png)

```text
RADIUS AUTH = Jumpcloud-Radius
Type = Keyed Balance
Authorize from PacketFence = Enabled
RADIUS ACCT = not configured
Accounting Type = Load Balance
```

`Authorize from PacketFence` remains enabled so JumpCloud validates credentials while PacketFence makes the final authorization decision.

---

## JumpCloud RADIUS Authentication Source

Path:

```text
Configuration
  -> Policies and Access Control
  -> Authentication Sources
```

![PacketFence JumpCloud RADIUS source](https://raw.githubusercontent.com/magnumit-nz/pf_unifi/main/docs/images/authsource-jumpcloudradius.png)

Example:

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

No PacketFence authorization rules are attached to this RADIUS source.

---

## JumpCloud LDAP Source

Example:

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

Use `memberOf` LDAP rules to map directory groups to PacketFence roles. Order rules from most specific to least specific.

---

## EAP Profiles

Path:

```text
Configuration
  -> System Configuration
  -> RADIUS
  -> EAP Profiles
```

### default

![PacketFence default EAP profile](https://raw.githubusercontent.com/magnumit-nz/pf_unifi/main/docs/images/eapprofile-default.png)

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

![PacketFence Jumpcloud-TTLS EAP profile](https://raw.githubusercontent.com/magnumit-nz/pf_unifi/main/docs/images/eapprofile-jumpcloudttls.png)

```text
Default EAP Type: TTLS
Expires: 60
Types: TTLS, MD5, MSCHAPv2, PEAP
TLS Profile: tls-common
TTLS Profile: tls-common
PEAP Profile: tls-common
Fast Profile: default
```

The `DEFAULT` realm uses `Jumpcloud-TTLS`.

---

## Connection Profiles

Path:

```text
Configuration
  -> Policies and Access Control
  -> Connection Profiles
```

### Wireless

![PacketFence wireless BYOD connection profile](https://raw.githubusercontent.com/magnumit-nz/pf_unifi/main/docs/images/connprofile-wireless.png)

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

![PacketFence wired 802.1X connection profile](https://raw.githubusercontent.com/magnumit-nz/pf_unifi/main/docs/images/connprofile-wired.png)

```text
Profile: Jumpcloud_Wired
Filter: Connection Type = Ethernet-EAP
Source: Jumpcloud
Automatically register devices: Enabled
Dot1x recompute role from portal: Enabled
MAC Auth recompute role from portal: Disabled
VLAN pool technique: username_hash
```

---

## MAB Filter

![PacketFence MAB RADIUS authorize filter](https://raw.githubusercontent.com/magnumit-nz/pf_unifi/main/docs/images/radius-filter.png)

```ini
[Unifi-MAC-Auth-Local]
scopes=packetfence.authorize
status=enabled
top_op=and
description=Keep UniFi MAC authentication local to PacketFence
merge_answer=yes
condition=node_info.category == "UVC"
answer.0=control:Proxy-To-Realm = local
answer.1=request:Realm = local
```

Both realm assignments are required in the tested implementation.

---

## Dynamic VLAN Reply

```text
Tunnel-Type = VLAN
Tunnel-Medium-Type = IEEE-802
Tunnel-Private-Group-Id = "<VLAN ID>"
```
