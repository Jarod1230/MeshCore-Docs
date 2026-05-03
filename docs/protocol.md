# Packet Format & Routing Protocol

> Source: [docs.meshcore.io/packet_format/](https://docs.meshcore.io/packet_format/), [docs.meshcore.io/payloads/](https://docs.meshcore.io/payloads/), [`src/Packet.h`](https://github.com/meshcore-dev/meshcore/blob/main/src/Packet.h)

## Packet Structure

Every MeshCore packet follows this layout:

```
[header (1 byte)] [transport_codes (4 bytes, optional)] [path_length (1 byte)] [path (variable)] [payload (variable)]
```

Maximum total packet size: **255 bytes** (`MAX_TRANS_UNIT`)  
Maximum payload size: **184 bytes** (`MAX_PACKET_PAYLOAD`)  
Maximum path size: **64 bytes** (`MAX_PATH_SIZE`)

All multi-byte integers use **little-endian** byte order (except CayenneLPP payloads, which are big-endian).

---

## Header Byte

The single-byte header encodes three fields in the bit layout `0bVVPPPPRR`:

```
Bits 0–1 (RR):   Route Type
Bits 2–5 (PPPP): Payload Type
Bits 6–7 (VV):   Payload Version
```

### Route Types (Bits 0–1)

> Source: [`src/Packet.h`](https://github.com/meshcore-dev/meshcore/blob/main/src/Packet.h)

| Value | Name | Description |
|-------|------|-------------|
| `0x00` | `TRANSPORT_FLOOD` | Flood routing with 4-byte transport codes |
| `0x01` | `FLOOD` | Standard flood routing (max 64 bytes path) |
| `0x02` | `DIRECT` | Direct point-to-point routing with known path |
| `0x03` | `TRANSPORT_DIRECT` | Direct routing with transport codes |

### Payload Types (Bits 2–5)

| Value | Name | Description |
|-------|------|-------------|
| `0x00` | `REQ` | Request (dest/src hashes + MAC) |
| `0x01` | `RESPONSE` | Reply to REQ or ANON_REQ |
| `0x02` | `TXT_MSG` | Plain text message |
| `0x03` | `ACK` | Acknowledgement |
| `0x04` | `ADVERT` | Node identity advertisement |
| `0x05` | `GRP_TXT` | Group text message (unverified sender) |
| `0x06` | `GRP_DATA` | Group datagram (unverified sender) |
| `0x07` | `ANON_REQ` | Anonymous request with ephemeral key |
| `0x08` | `PATH` | Returned path (route reply) |
| `0x09` | `TRACE` | Path tracing with SNR collection |
| `0x0A` | `MULTIPART` | Segment of a larger packet group |
| `0x0B` | `CONTROL` | Unencrypted control/discovery data |
| `0x0F` | `RAW_CUSTOM` | Custom/encrypted raw data |

### Payload Versions (Bits 6–7)

| Value | Hash Size | MAC Size | Status |
|-------|-----------|----------|--------|
| `0x00` | 1 byte | 2 bytes | Current |
| `0x01`–`0x03` | Enhanced | Enhanced | Future |

---

## Path Length Byte

```
Bits 0–5: Hop count (0–63)
Bits 6–7: Hash size code
  0b00 = 1 byte per hop hash
  0b01 = 2 bytes per hop hash
  0b10 = 3 bytes per hop hash
```

Multi-byte path hashes provide better network analysis and loop detection but increase packet overhead. Configurable via `set path.hash.mode 0|1|2`.

---

## Transport Codes

Present only for `TRANSPORT_FLOOD` (0x00) and `TRANSPORT_DIRECT` (0x03) route types. Always 4 bytes. Used to carry additional transport-layer metadata.

---

## Payload Formats

> Source: [docs.meshcore.io/payloads/](https://docs.meshcore.io/payloads/)

### 1. Node Advertisement (`ADVERT` — 0x04)

Announces a node's existence to the network:

- Public key (32 bytes)
- Unix timestamp (4 bytes)
- Ed25519 signature (64 bytes)
- Optional fields: GPS coordinates, feature flags, node name

### 2. Acknowledgement (`ACK` — 0x03)

Confirms message receipt:

- CRC checksum of the acknowledged packet

### 3. Returned Path (`PATH` — 0x08)

Describes the route a packet took from its originator:

- Path length
- Sequence of node hashes
- Optional additional payload

### 4. Request (`REQ` — 0x00)

Application-specific request with destination and source hashes:

- Destination hash (1–3 bytes)
- Source hash (1–3 bytes)
- 2-byte MAC
- Unix timestamp
- Application data (e.g., `get stats`, `keepalive`)

### 5. Response (`RESPONSE` — 0x01)

Reply to a REQ or ANON_REQ:

- Opaque application data

### 6. Plain Text Message (`TXT_MSG` — 0x02)

Direct encrypted message:

- Unix timestamp (4 bytes)
- Message type byte
- UTF-8 text (encrypted)

### 7. Anonymous Request (`ANON_REQ` — 0x07)

Request with ephemeral sender key:

- Sender's ephemeral public key
- Encrypted payload

### 8. Group Text Message (`GRP_TXT` — 0x05)

Channel broadcast:

- Channel hash (derived from channel name/secret)
- Encrypted content (same format as TXT_MSG)

### 9. Group Datagram (`GRP_DATA` — 0x06)

Binary channel broadcast:

- 16-bit data type identifier (see [Number Allocations](number-allocations.md))
- Length field
- Payload data

### 10. Control Data (`CONTROL` — 0x0B)

Unencrypted control packets with subtypes:

- `DISCOVER_REQ` — discover direct neighbors
- `DISCOVER_RESP` — response to discovery

### 11. Multi-part (`MULTIPART` — 0x0A)

For data larger than a single LoRa frame.

### 12. Custom (`RAW_CUSTOM` — 0x0F)

No defined format — raw data with application-defined encryption.

---

## Routing

### Flood Routing

The default routing mode. A packet is forwarded by every repeater that receives it until either:
- The maximum hop count (up to 64) is reached
- A duplicate is detected (loop prevention)

**Loop detection modes** (configurable via `set loop.detect`):
- `off` — no loop detection
- `minimal` — basic deduplication
- `moderate` — balanced detection
- `strict` — aggressive deduplication

### Direct Routing

When a path to the destination is known (from a previous TRACE or PATH reply), packets are sent along the specific route rather than being flooded. More efficient but requires known topology.

### Zero-Hop

Transmits only to direct LoRa neighbors. Used for `advert.zerohop` and discovery commands.

---

## Duty Cycle

MeshCore enforces configurable transmit duty cycle limits to comply with regional radio regulations and prevent channel congestion:

```
get/set dutycycle <1–100>   # Percentage limit (default: 50%)
```

The `Dispatcher` class tracks air time for both TX and RX and enforces the configured budget.

---

## Number Allocations for GRP_DATA

> Source: [docs.meshcore.io/number_allocations/](https://docs.meshcore.io/number_allocations/)

The 16-bit data type field in `GRP_DATA` payloads:

| Range | Purpose |
|-------|---------|
| `0x0000`–`0x00FF` | Reserved for internal use |
| `0x0100`–`0xFEFF` | Custom applications (submit PR to reserve) |
| `0xFF00`–`0xFFFF` | Reserved for testing/development |

To reserve a range outside `0xFF00`–`0xFFFF`, you must demonstrate a working application and submit a pull request to the allocation table.
