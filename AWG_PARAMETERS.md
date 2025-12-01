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

## Anti-DPI Configuration (QUIC Masquerading)

The following configurations have been **tested with nDPI** and successfully defeat WireGuard detection while making traffic appear as QUIC.

### How DPI Detects WireGuard

nDPI detects WireGuard by checking:
1. `payload[1] == 0 && payload[2] == 0 && payload[3] == 0` (reserved bytes must be zero)
2. `payload[0]` must be message type 1, 2, 3, or 4
3. Specific packet sizes: 148 (init), 92 (response), 64 (cookie)

### How DPI Detects QUIC

nDPI detects QUIC by checking:
1. `payload[0] & 0x40` (QUIC fixed bit must be set)
2. For long header: `payload[0] & 0x80` (init/handshake packets)
3. For short header: only 0x40 bit set (transport packets)

### Recommended QUIC-Like Configuration

Use UDP port 443 with these settings to make traffic look like QUIC to Google:

```ini
[Interface]
PrivateKey = <key>
Address = 10.0.0.2/32
# QUIC-like magic headers (tested with nDPI - detected as QUIC, not WireGuard)
H1 = 17089       # 0x000042C1 -> [0xC1, 0x42, 0x00, 0x00] - QUIC long header style
H2 = 17090       # 0x000042C2 -> [0xC2, 0x42, 0x00, 0x00]
H3 = 17091       # 0x000042C3 -> [0xC3, 0x42, 0x00, 0x00]
H4 = 16961       # 0x00004241 -> [0x41, 0x42, 0x00, 0x00] - QUIC short header style
# Optional: Change packet sizes to avoid WireGuard size signatures
S1 = 16          # Init: 148+16=164 bytes (not 148)
S2 = 16          # Response: 92+16=108 bytes (not 92)
S3 = 16          # Cookie: 64+16=80 bytes (not 64)
S4 = 0           # Transport packets vary anyway
# Optional: Send junk before handshake
Jc = 4
Jmin = 50
Jmax = 200
# Optional: Send QUIC Initial-like I-packet before handshake
I1 = <b 0xC000000001><b 0x08><r 8><b 0x08><r 8><b 0x00><b 0x4492><r 1170>

[Peer]
PublicKey = <key>
Endpoint = server.example.com:443
AllowedIPs = 0.0.0.0/0
```

### Magic Header Value Calculation

Magic headers are stored as **little-endian 32-bit integers**. To calculate values:

| Desired Bytes | Calculation | Decimal Value |
|---------------|-------------|---------------|
| `[0xC1, 0x42, 0x00, 0x00]` | 0x000042C1 | 17089 |
| `[0xC2, 0x42, 0x00, 0x00]` | 0x000042C2 | 17090 |
| `[0x41, 0x42, 0x00, 0x00]` | 0x00004241 | 16961 |
| `[0x41, 0x42, 0x02, 0x01]` | 0x01024241 | 16925249 |

**Key requirements for QUIC masquerading:**
- `byte[0]` should have 0x40 bit set (0x40-0x7F for short header, 0xC0-0xFF for long header)
- `byte[1]` MUST be non-zero (this defeats WireGuard detection)

### Best Configuration for Maximum DPI Bypass

For maximum resistance against all DPI systems:

```ini
H1 = 16925249    # [0x41, 0x42, 0x02, 0x01] - all bytes meaningful
H2 = 16925250    # [0x42, 0x42, 0x02, 0x01]
H3 = 16925251    # [0x43, 0x42, 0x02, 0x01]
H4 = 16925252    # [0x44, 0x42, 0x02, 0x01]
S1 = 16
S2 = 16
S3 = 16
Jc = 5
Jmin = 50
Jmax = 300
```

### I-Packet QUIC Initial Specification

To send a packet that looks exactly like a QUIC Initial (≥1200 bytes required):

```
I1 = <b 0xC000000001><b 0x08><r 8><b 0x08><r 8><b 0x00><b 0x4492><r 1170>
```

This creates:
- `0xC0` - QUIC long header (Initial packet)
- `0x00000001` - QUIC version 1
- `0x08` + 8 random bytes - Destination Connection ID
- `0x08` + 8 random bytes - Source Connection ID
- `0x00` - No token
- `0x4492` - Payload length (~1170 in QUIC varint)
- 1170 random bytes - Encrypted payload

Total: ~1196 bytes (meets QUIC Initial minimum of 1200 bytes)

### Verification

Test your configuration with nDPI:
```bash
# Capture traffic
tcpdump -i eth0 udp port 443 -w capture.pcap

# Analyze with nDPI
ndpiReader -i capture.pcap
```

Expected output should show "QUIC" instead of "WireGuard".

## Implementation Notes

- Kernel module file: `src/device.h` - contains `wg_device` structure with all parameters
- Magic header handling: `src/magic_header.c` - supports single values and ranges
- Junk packet logic: `src/junk.c` - I-packet parsing and generation
- Netlink interface: `src/netlink.c` - parameter configuration via netlink
- UAPI definitions: `src/uapi/wireguard.h` - netlink attribute definitions
