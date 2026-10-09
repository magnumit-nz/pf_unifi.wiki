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


## MAC Authentication Bypass on UniFi Switch Ports

For devices that cannot perform normal 802.1X authentication, configure the applicable UniFi switch port for MAC-based authentication.

Open the switch port's **Port Security** settings and configure:

| Setting | Value |
| --- | --- |
| MAC Address Filter | Disabled |
| 802.1X Control | `MAC-Based` |
| Idle Timeout | `300 seconds` |
| Port Isolation | Disabled |

![UniFi MAC-based port authentication](https://raw.githubusercontent.com/magnumit-nz/pf_unifi/main/docs/images/unifi-mac-based.png)

With `802.1X Control` set to `MAC-Based`, UniFi uses the connected device's MAC address as the identity presented to RADIUS.

The endpoint must already be registered in PacketFence with:

```text
Category = UVC
```

PacketFence then matches the local MAB authorize filter:

```text
node_info.category == "UVC"
```

and keeps the request local with:

```text
Proxy-To-Realm = local
Realm = local
```

Normal wired 802.1X clients should continue to use the `Ethernet-EAP` connection profile.
