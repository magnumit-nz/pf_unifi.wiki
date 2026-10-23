# Architecture and Design Decisions

This page explains the intent behind the tested PacketFence + UniFi + JumpCloud design. The detailed build settings remain on the configuration pages.

## Reference Architecture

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
PacketFence role / policy
  |
  v
Dynamic VLAN
```

For registered UVC devices using MAC Authentication Bypass (MAB):

```text
UVC device
  |
  v
UniFi switch port (MAC-Based)
  |
  v
PacketFence
  |
  | node_info.category == "UVC"
  v
Unifi-MAC-Auth-Local
  |
  +-- Proxy-To-Realm = local
  +-- Realm = local
  |
  v
UVC role / assigned VLAN
```

## Design Decisions

### UniFi sends RADIUS to PacketFence

UniFi APs and switches use PacketFence as their RADIUS server. PacketFence is therefore the common policy and enforcement point for both wired and wireless access.

### JumpCloud RADIUS validates user credentials

Normal 802.1X user authentication is proxied by PacketFence to JumpCloud RADIUS. JumpCloud answers the credential question; it does not own the final network-access decision in this design.

### JumpCloud LDAP supplies authorization context

PacketFence uses JumpCloud LDAP group membership to select the appropriate PacketFence role after authentication.

### PacketFence owns the final role and VLAN decision

PacketFence evaluates its policy and returns the RADIUS VLAN attributes consumed by UniFi:

```text
Tunnel-Type = VLAN
Tunnel-Medium-Type = IEEE-802
Tunnel-Private-Group-Id = <VLAN ID>
```

This keeps identity validation separate from network policy.

### Keep the working NULL realm path for user 802.1X

The tested PEAP/MSCHAPv2 path uses the existing JumpCloud proxy realm. MAB is redirected selectively instead of changing the NULL realm globally.

### Keep registered UVC MAB local to PacketFence

The tested MAB filter matches the explicit PacketFence node category:

```text
node_info.category == "UVC"
```

and sets both:

```text
control:Proxy-To-Realm = local
request:Realm = local
```

Using the registered node category makes local MAB an explicit administrator decision rather than relying on a MAC-shaped username or an early connection-type guess.

### Wired and wireless access remain separate

The tested design uses separate PacketFence connection profiles for wired 802.1X and wireless BYOD. This makes profile selection easier to troubleshoot and allows each access method to evolve independently.

## Security Boundary for MAB

MAB is based on a MAC address and is therefore spoofable. It should not be treated as equivalent to certificate- or credential-based authentication. The effective trust boundary in this implementation is the combination of:

```text
physical switch port
+ explicit PacketFence registration
+ UVC category
+ restricted UVC role/VLAN
```

See [[Security Notes]] for additional hardening considerations.

## Related Pages

- [[PacketFence Configuration]]
- [[Policies and Access Control]]
- [[UniFi Configuration]]
- [[Troubleshooting]]
- [[Security Notes]]
