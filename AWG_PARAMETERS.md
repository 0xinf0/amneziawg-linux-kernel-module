# AmneziaWG Obfuscation Parameters

This kernel module is compatible with the AmneziaWG Go client (amneziawg-go).

## Supported Parameters

### Junk Packet Parameters
| Parameter | Description | Range |
|-----------|-------------|-------|
| **Jc** | Number of junk packets to send before handshake | 0-128 (recommended: 3-10) |
| **Jmin** | Minimum size of junk packets (bytes) | 0-1280 |
| **Jmax** | Maximum size of junk packets (bytes) | Jmin < Jmax ≤ 1280 |

### Padding Parameters (S1-S4)
| Parameter | Description | Max Size |
|-----------|-------------|----------|
| **S1** | Padding added before Init packet (148 bytes) | ≤1132 bytes |
| **S2** | Padding added before Response packet (92 bytes) | ≤1188 bytes |
| **S3** | Padding added before Cookie packet (64 bytes) | ≤1216 bytes |
| **S4** | Padding added before Transport packets | ≤1264 bytes |

**Note:** S1 + 56 must not equal S2 (to avoid ambiguous packet identification).

### Magic Header Parameters (H1-H4)
| Parameter | Description | Replaces Type |
|-----------|-------------|---------------|
| **H1** | Init packet magic header | Type 1 |
| **H2** | Response packet magic header | Type 2 |
| **H3** | Cookie packet magic header | Type 3 |
| **H4** | Transport packet magic header | Type 4 |

Headers can be specified as single values or ranges (e.g., "5" or "5-10").
All four headers must be unique and non-overlapping.

### I-Packet Parameters (I1-I5)
Special obfuscation packets sent before the handshake. Format: `<tag value><tag value>...`

Supported tags:
| Tag | Description | Example |
|-----|-------------|---------|
| `b` | Static bytes (hex) | `<b 0x0102030405>` |
| `t` | Unix timestamp (4 bytes) | `<t>` |
| `r` | Random bytes | `<r 16>` |
| `rc` | Random characters (a-zA-Z) | `<rc 10>` |
| `rd` | Random digits (0-9) | `<rd 8>` |
| `c` | Packet counter (4 bytes) | `<c>` |

Example: `I1=<b 0x48454C4C4F><r 20><t>` sends "HELLO" + 20 random bytes + timestamp.

## WireGuard Compatibility

To maintain compatibility with standard WireGuard servers, use:
```
Jc=0, Jmin=0, Jmax=0
S1=0, S2=0, S3=0, S4=0
H1=1, H2=2, H3=3, H4=4
```

## Example Configuration

```ini
[Interface]
PrivateKey = <key>
Address = 10.0.0.2/32
Jc = 4
Jmin = 50
Jmax = 1000
S1 = 20
S2 = 76
H1 = 39131278
H2 = 832138185
H3 = 1436957857
H4 = 1635877746

[Peer]
PublicKey = <key>
Endpoint = server:51820
AllowedIPs = 0.0.0.0/0
```

## Implementation Notes

- Kernel module file: `src/device.h` - contains `wg_device` structure with all parameters
- Magic header handling: `src/magic_header.c` - supports single values and ranges
- Junk packet logic: `src/junk.c` - I-packet parsing and generation
- Netlink interface: `src/netlink.c` - parameter configuration via netlink
- UAPI definitions: `src/uapi/wireguard.h` - netlink attribute definitions
