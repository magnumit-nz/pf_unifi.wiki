# PacketFence + UniFi + JumpCloud NAC

This wiki documents a working PacketFence 15 NAC design using UniFi network infrastructure with JumpCloud RADIUS and LDAP.

> **Sanitisation notice**
>
> Hostnames, IP addresses, VLAN IDs, usernames, MAC addresses, directory identifiers and organisational role names have been anonymised or replaced with example values.

## Architecture

```text
Client
  |
  v
UniFi AP / Switch
  |
  | RADIUS 1812 / 1813
  v
PacketFence
  |
  +---- Authentication ----> JumpCloud RADIUS
  |
  +---- Authorization -----> JumpCloud LDAP
  |
  v
PacketFence role / VLAN policy
  |
  v
UniFi dynamic VLAN
```

## Documentation

- [[Architecture]]
- [[PacketFence Configuration]]
- [[Policies and Access Control]]
- [[UniFi Configuration]]
- [[Troubleshooting]]
- [[Security Notes]]
