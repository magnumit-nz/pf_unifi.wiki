# UniFi Configuration

## PacketFence RADIUS Profile

![UniFi PacketFence RADIUS profile](https://raw.githubusercontent.com/magnumit-nz/pf_unifi/main/docs/images/unifi-packetfence-radius-profile.png)

Create a RADIUS profile for PacketFence.

Enable:

- **RADIUS Assigned VLAN Support -> Wired Networks**
- **RADIUS Assigned VLAN Support -> Wireless Networks**
- **Accounting Servers**

Leave TLS disabled when using standard RADIUS over UDP.

### Authentication Server

| Setting | Example |
| --- | --- |
| IP Address | `192.0.2.10` |
| Port | `1812` |
| Shared Secret | `<RADIUS_SHARED_SECRET>` |

### Accounting Server

| Setting | Example |
| --- | --- |
| IP Address | `192.0.2.10` |
| Port | `1813` |
| Shared Secret | `<RADIUS_SHARED_SECRET>` |

The tested configuration leaves **Interim Update Interval** disabled.

## Dynamic VLANs

UniFi accepts:

```text
Tunnel-Type = VLAN
Tunnel-Medium-Type = IEEE-802
Tunnel-Private-Group-Id = "<VLAN ID>"
```
