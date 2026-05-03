# Companion Protocol

> Source: [docs.meshcore.io/companion_protocol/](https://docs.meshcore.io/companion_protocol/), [docs.meshcore.io/kiss_modem_protocol/](https://docs.meshcore.io/kiss_modem_protocol/)

The Companion Protocol connects external client applications (mobile apps, web clients, developer tools) to a MeshCore Companion Radio firmware node. It is exposed over **BLE**, **USB Serial**, and **WiFi**.

---

## BLE Connection

### Service and Characteristics

The BLE interface uses a Nordic UART Service (NUS) profile:

| UUID | Direction | Description |
|------|-----------|-------------|
| `6E400001-B5A3-F393-E0A9-E50E24DCCA9E` | — | Service UUID |
| `6E400002-B5A3-F393-E0A9-E50E24DCCA9E` | App → Firmware (RX) | Write characteristic |
| `6E400003-B5A3-F393-E0A9-E50E24DCCA9E` | Firmware → App (TX) | Notify characteristic |

---

## General Protocol Rules

- All packets begin with a **1-byte type identifier**
- Multi-byte integers use **little-endian** byte order (except CayenneLPP data, which is big-endian)
- Strings are **UTF-8** encoded
- Commands must be sent **sequentially** with timeouts (typically 5 seconds per command)
- The device may send **asynchronous notifications** (`PACKET_MESSAGES_WAITING`) at any time

---

## Packet Types

### Device → App (Response Packets)

| Value | Name | Description |
|-------|------|-------------|
| `0x00` | `PACKET_OK` | Command success |
| `0x01` | `PACKET_ERROR` | Command failure |
| `0x05` | `PACKET_SELF_INFO` | Device self-information |
| `0x06` | `PACKET_MSG_SENT` | Message send confirmation |
| `0x07` | `PACKET_CONTACT_MSG_RECV` | Received direct message (standard) |
| `0x08` | `PACKET_CHANNEL_MSG_RECV` | Received channel message (standard) |
| `0x0A` | `PACKET_NO_MORE_MSGS` | Message queue is empty |
| `0x0C` | `PACKET_BATTERY` | Battery/storage data |
| `0x0D` | `PACKET_DEVICE_INFO` | Device specifications |
| `0x10` | `PACKET_CONTACT_MSG_RECV` V3 | Received direct message with SNR |
| `0x11` | `PACKET_CHANNEL_MSG_RECV` V3 | Received channel message with SNR |
| `0x12` | `PACKET_CHANNEL_INFO` | Channel configuration |
| `0x83` | `PACKET_MESSAGES_WAITING` | New messages available (async) |

### App → Device (Command Packets)

| Value | Name | Description |
|-------|------|-------------|
| `0x01` | `APP_START` | Initialize connection |
| `0x03 0x00` | `SEND_CHANNEL_MESSAGE` | Send text to channel |
| `0x0A` | `GET_MESSAGE` | Retrieve next queued message |
| `0x14` | `GET_BATTERY` | Query battery voltage and storage |
| `0x16 0x03` | `DEVICE_QUERY` | Retrieve device specifications |
| `0x1F + index` | `GET_CHANNEL` | Fetch channel configuration |
| `0x20 + data` | `SET_CHANNEL` | Create or update channel (50 bytes total) |
| `0x3E + data` | `SEND_CHANNEL_DATA_DATAGRAM` | Send binary data to channel |

---

## Key Commands in Detail

### APP_START (`0x01`)

Initializes the BLE/serial connection. The device responds with `PACKET_SELF_INFO`.

### DEVICE_QUERY (`0x16 0x03`)

Retrieves device specifications. Response: `PACKET_DEVICE_INFO`.

### GET_CHANNEL (`0x1F` + 1-byte index)

Fetches configuration for channel at `index` (0–7). Response: `PACKET_CHANNEL_INFO`.

### SET_CHANNEL (`0x20` + index + data)

Creates or updates a channel. Total: 50 bytes.
- 1 byte: index (0–7)
- 32 bytes: channel name (UTF-8, zero-padded)
- 16 bytes: channel secret

### SEND_CHANNEL_MESSAGE (`0x03 0x00` + data)

```
Byte 0:     0x03
Byte 1:     0x00
Byte 2:     channel index
Bytes 3–6:  Unix timestamp (uint32, little-endian)
Bytes 7+:   UTF-8 message text
```

### SEND_CHANNEL_DATA_DATAGRAM (`0x3E` + data)

```
Byte 0:     0x3E
Bytes 1–2:  16-bit data type (little-endian)
Byte 3:     channel index
Bytes 4+:   payload (max 163 bytes)
```

### GET_BATTERY (`0x14`)

Response (`PACKET_BATTERY`) includes battery voltage in mV and storage information.

### GET_MESSAGE (`0x0A`)

Retrieves the next message from the device queue. Returns either a message packet or `PACKET_NO_MORE_MSGS`.

---

## Channel Management

| Channel Type | Key Derivation |
|-------------|---------------|
| Public | Fixed 16-byte key shared by all clients |
| Hashtag | First 16 bytes of SHA-256 hash of channel name |
| Private | Randomly generated 16-byte secret |

- Channel indices: **0–7**
- Index 0: Reserved for public messaging

---

## Message Formats

### Channel Message (`PACKET_CHANNEL_MSG_RECV`)

| Field | Size | Description |
|-------|------|-------------|
| Channel index | 1 byte | Channel (0–7) |
| Path length | 1 byte | Number of hops |
| Text type | 1 byte | Message type flag |
| Timestamp | 4 bytes | Unix epoch (little-endian) |
| Text | variable | UTF-8 message content |

V3 variant adds SNR metric at the end.

### Contact Message (`PACKET_CONTACT_MSG_RECV`)

| Field | Size | Description |
|-------|------|-------------|
| Sender pubkey prefix | variable | Partial public key for identification |
| Path data | variable | Route information |
| Timestamp | 4 bytes | Unix epoch (little-endian) |
| Message | variable | UTF-8 message content |

V3 variant adds SNR metric.

---

## KISS Modem Protocol

> Source: [docs.meshcore.io/kiss_modem_protocol/](https://docs.meshcore.io/kiss_modem_protocol/)

The KISS Modem firmware exposes a standard KISS protocol interface over USB serial (115200 baud, 8N1, no flow control).

### Frame Structure

Follows the KA9Q/K3MC KISS standard:

| Byte | Value | Meaning |
|------|-------|---------|
| `FEND` | `0xC0` | Frame boundary |
| `FESC` | `0xDB` | Escape character |
| `TFEND` | `0xDC` | Escaped FEND |
| `TFESC` | `0xDD` | Escaped FESC |

Maximum unescaped frame size: **512 bytes**.

### Standard KISS Commands

**Host → TNC:**

| Command | Code | Description |
|---------|------|-------------|
| Data | `0x00` | Packet transmission |
| TXDELAY | `0x01` | Delay before transmit |
| Persistence | `0x02` | CSMA parameter |
| SlotTime | `0x03` | Channel polling interval |
| SetHardware | `0x06` | MeshCore extensions |

**TNC → Host:**

| Command | Code | Description |
|---------|------|-------------|
| Data | `0x00` | Received packet (max 255 bytes) |
| Various | — | Telemetry responses |

### SetHardware Extensions (`0x06`)

MeshCore-specific sub-commands for the `SetHardware` KISS command. The first data byte defines the sub-command (0x01–0x1A for requests):

| Sub-command | Function |
|-------------|----------|
| `GetIdentity` | Retrieve device identity |
| `SignData` | Ed25519 sign data |
| `EncryptData` | AES-128 encrypt |
| `DecryptData` | AES-128 decrypt |
| `SetRadio` | Set radio parameters |
| `GetRadio` | Get current radio parameters |
| `GetVersion` | Firmware version |
| `GetBattery` | Battery voltage |
| `GetStats` | Network statistics |
| `GetSensors` | Sensor readings |

### Cryptographic Algorithms (KISS Modem)

| Function | Algorithm |
|----------|-----------|
| Signing | Ed25519 |
| Key exchange | X25519 (ECDH) |
| Encryption | AES-128 with HMAC-SHA256 |
| Hashing | SHA-256 |

### Error Codes

`InvalidLength`, `InvalidParam`, `NoCallback`, `MacFailed`, `UnknownCmd`, `EncryptFailed`

---

## QR Codes

> Source: [docs.meshcore.io/qr_codes/](https://docs.meshcore.io/qr_codes/)

QR codes allow sharing contacts and channel configurations.

### Add Channel

```
meshcore://channel/add?name=Public&secret=8b3387e9c5cdea6ac9e5edbaa115cd72
```

| Parameter | Description |
|-----------|-------------|
| `name` | Channel name (URL-encoded) |
| `secret` | 16-byte secret as 32 hex characters |

### Add Contact

```
meshcore://contact/add?name=Example+Contact&public_key=9cd8fcf22a47333b591d96a2b848b73f457b1bb1a3ea2453a885f9e5787765b1&type=1
```

| Parameter | Description |
|-----------|-------------|
| `name` | Contact name (URL-encoded) |
| `public_key` | 32-byte public key as 64 hex characters |
| `type` | Contact type: `1`=Companion, `2`=Repeater, `3`=Room Server, `4`=Sensor |

---

## Stats Binary Frames

> Source: [docs.meshcore.io/stats_binary_frames/](https://docs.meshcore.io/stats_binary_frames/)

Statistics are retrieved via binary frames (all little-endian).

### Request Format

`CMD_GET_STATS (0x38)` + 1-byte subtype:
- `0x00` — Core stats
- `0x01` — Radio stats
- `0x02` — Packet stats

### STATS_TYPE_CORE Response (11 bytes)

| Offset | Type | Field | Description |
|--------|------|-------|-------------|
| 0 | `uint8_t` | response_code | `0x18` |
| 1 | `uint8_t` | stats_type | `0x00` |
| 2 | `uint16_t` | battery_mv | Battery voltage (mV) |
| 4 | `uint32_t` | uptime_secs | Uptime (seconds) |
| 8 | `uint16_t` | errors | Error bitmask |
| 10 | `uint8_t` | queue_len | Queue length |

### STATS_TYPE_RADIO Response (14 bytes)

| Offset | Type | Field | Description |
|--------|------|-------|-------------|
| 0 | `uint8_t` | response_code | `0x18` |
| 1 | `uint8_t` | stats_type | `0x01` |
| 2 | `int16_t` | noise_floor | Noise floor (dBm) |
| 4 | `int8_t` | last_rssi | Last RSSI (dBm) |
| 5 | `int8_t` | last_snr | Last SNR × 4 (divide by 4) |
| 6 | `uint32_t` | tx_air_secs | Total TX air time (seconds) |
| 10 | `uint32_t` | rx_air_secs | Total RX air time (seconds) |

### STATS_TYPE_PACKETS Response (26 or 30 bytes)

| Offset | Type | Field | Description |
|--------|------|-------|-------------|
| 0 | `uint8_t` | response_code | `0x18` |
| 1 | `uint8_t` | stats_type | `0x02` |
| 2 | `uint32_t` | recv | Packets received |
| 6 | `uint32_t` | sent | Packets sent |
| 10 | `uint32_t` | flood_tx | Flood transmissions |
| 14 | `uint32_t` | direct_tx | Direct transmissions |
| 18 | `uint32_t` | flood_rx | Flood receptions |
| 22 | `uint32_t` | direct_rx | Direct receptions |
| 26 | `uint32_t` | recv_errors | CRC errors (30-byte variant only) |
