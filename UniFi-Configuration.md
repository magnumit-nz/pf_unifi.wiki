# UniFi Configuration

Create a RADIUS profile for PacketFence.

Enable:
- Wired RADIUS-assigned VLAN support
- Wireless RADIUS-assigned VLAN support
- Accounting Servers

Use:

```text
Authentication: UDP/1812
Accounting:     UDP/1813
```

Example PacketFence server:

```text
192.0.2.10
```

PacketFence returns standard dynamic VLAN attributes:

```text
Tunnel-Type = VLAN
Tunnel-Medium-Type = IEEE-802
Tunnel-Private-Group-Id = "<VLAN ID>"
```

The RADIUS profile screenshot is maintained in the source repository:

https://github.com/magnumit-nz/pf_unifi/blob/main/docs/images/unifi-packetfence-radius-profile.png
