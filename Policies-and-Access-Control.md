# Policies and Access Control

## Policy Flow

```text
Connection Profile
      |
      v
EAP Profile
      |
      v
Realm
      |
      v
JumpCloud RADIUS
      |
      v
JumpCloud LDAP
      |
      v
Authentication Rule
      |
      v
PacketFence Role
      |
      v
Dynamic VLAN
```

## Rule Ordering

Use the most specific LDAP group rules first.

Example:

```text
1. Privileged users
2. Specialist users
3. Student cohorts
4. General staff
5. Broad Wi-Fi entitlement
```

## Local MAB

Use an explicit PacketFence node category for trusted MAB devices:

```text
Registered endpoint
      |
      v
node_info.category == "UVC"
      |
      v
Realm = local
Proxy-To-Realm = local
      |
      v
UVC role
      |
      v
UVC VLAN
```

Avoid using `Ethernet-NoEAP` as the sole early authorize-stage detector because legitimate wired PEAP can be caught too early.
