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

Use `memberOf` LDAP conditions to map JumpCloud groups to PacketFence roles.

Order rules from most specific to least specific.

For local MAB, use an explicit node category and force both `Proxy-To-Realm` and `Realm` to `local`.
