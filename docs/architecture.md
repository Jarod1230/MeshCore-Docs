# System Architecture

> Source: Source code analysis of [`src/`](https://github.com/meshcore-dev/meshcore/tree/main/src) and [`include/`](https://github.com/meshcore-dev/meshcore/tree/main/include)

## Overview

MeshCore is built as a **portable C++ framework**. The codebase cleanly separates platform-independent routing logic from hardware-specific board implementations.

```
Application Layer     (examples/companion_radio, simple_repeater, ...)
        ↓
Mesh Layer            (Mesh class, routing, encryption)
        ↓
Dispatcher Layer      (packets, queues, duty cycle)
        ↓
Radio Abstraction     (RadioLib-based)
        ↓
Hardware (ESP32, nRF52, RP2040, STM32)
```

---

## Source Code Structure

### Directories

```
meshcore/
├── src/                    # Core library
│   ├── MeshCore.h          # Main header, constants, abstract classes
│   ├── Mesh.h / Mesh.cpp   # Routing logic, packet processing
│   ├── Dispatcher.h/.cpp   # Send/receive packets, duty cycle
│   ├── Packet.h/.cpp       # Packet structure and serialization
│   ├── Identity.h/.cpp     # Cryptography, key pairs
│   ├── Utils.h/.cpp        # Utility functions
│   └── helpers/            # Additional helper functions
├── include/                # Shared headers
├── examples/               # Example applications
│   ├── companion_radio/
│   ├── kiss_modem/
│   ├── simple_repeater/
│   ├── simple_room_server/
│   ├── simple_secure_chat/
│   └── simple_sensor/
├── boards/                 # Board-specific configurations (JSON)
├── variants/               # Platform variants
├── arch/                   # Architecture-specific code
├── docs/                   # Official documentation source files
└── platformio.ini          # Build configuration
```

---

## Core Classes

### `MainBoard` (MeshCore.h)

Abstract interface for all hardware boards:

```cpp
// Source: src/MeshCore.h
class MainBoard {
  virtual uint32_t getBattMilliVolts();
  virtual float getMCUTemperature();
  virtual void reboot();
  virtual void sleep(uint32_t ms);
  virtual void startOTAUpdate();
  // GPIO, status queries, shutdown reasons ...
};
```

### `RTCClock` (MeshCore.h)

Real-time clock abstraction using Unix epoch timestamps:

```cpp
virtual uint32_t getCurrentTime();       // UNIX epoch seconds
virtual void setCurrentTime(uint32_t);
virtual uint32_t getCurrentTimeUnique(); // Monotonically increasing
```

### `Radio` (Dispatcher.h)

Abstracts the radio module (RadioLib-based):

```cpp
virtual bool recvRaw(uint8_t* buf, size_t* len, float* snr, float* rssi);
virtual bool startSendRaw(const uint8_t* buf, size_t len);
virtual bool isSendComplete();
// Noise floor calibration, AGC reset, RSSI/SNR queries
```

### `PacketManager` (Dispatcher.h)

Manages packet pools and queues:

```cpp
Packet* allocNew();
void queueOutbound(Packet* p);
Packet* getNextOutbound();
void queueInbound(Packet* p);
```

### `Dispatcher` (Dispatcher.h)

System layer for packet scheduling and duty cycle control:

```cpp
// "Low system task that manages incoming packet detection and outgoing packet scheduling"
void begin(Radio*, PacketManager*, MillisecondClock*);
void loop();
void sendPacket(Packet*);
```

### `Mesh` (Mesh.h) — inherits from `Dispatcher`

Main class for routing and encryption:

```cpp
// Packet creation
void createAdvert(Packet*);
void createDatagram(Packet*, const Identity& dest, ...);
void createGroupDatagram(Packet*, const GroupChannel&, ...);

// Sending
void sendFlood(Packet*);     // Flood routing (up to 64 hops)
void sendDirect(Packet*);    // Direct routing with known path
void sendZeroHop(Packet*);   // Direct neighbors only

// Callbacks (virtual, override in application)
virtual void onPeerDataRecv(Packet*, Identity&);
virtual void onGroupDataRecv(Packet*, GroupChannel&);
virtual void onTraceRecv(Packet*);
virtual void onAckRecv(Packet*);
```

### `Identity` / `LocalIdentity` (Identity.h)

Cryptographic identity:

```cpp
class Identity {
  uint8_t pub_key[PUB_KEY_SIZE];  // 32 bytes, Ed25519 public key
  bool verify(const uint8_t* msg, size_t len, const uint8_t* sig);
};

class LocalIdentity : public Identity {
  uint8_t prv_key[PRV_KEY_SIZE];  // 64 bytes, Ed25519 private key
  void sign(const uint8_t* msg, size_t len, uint8_t* sig);
  void calcSharedSecret(const Identity& peer, uint8_t* secret);
};
```

---

## Important Constants

> Source: [`src/MeshCore.h`](https://github.com/meshcore-dev/meshcore/blob/main/src/MeshCore.h)

| Constant | Value | Description |
|----------|-------|-------------|
| `MAX_PACKET_PAYLOAD` | 184 | Maximum payload size in bytes |
| `MAX_PATH_SIZE` | 64 | Maximum path size in bytes |
| `MAX_TRANS_UNIT` | 255 | Maximum transmission unit (LoRa MTU) |
| `PUB_KEY_SIZE` | 32 | Ed25519 public key (bytes) |
| `PRV_KEY_SIZE` | 64 | Ed25519 private key (bytes) |
| `SIGNATURE_SIZE` | 64 | Ed25519 signature (bytes) |
| `CIPHER_KEY_SIZE` | 16 | AES-128 key (bytes) |
| `CIPHER_BLOCK_SIZE` | 16 | AES block size (bytes) |
| `CIPHER_MAC_SIZE` | 2 | HMAC checksum in packet (bytes) |
| `MAX_HASH_SIZE` | 8 | Maximum hash size (bytes) |
| `MAX_ADVERT_DATA_SIZE` | 32 | Maximum advert payload size |

---

## Build System

MeshCore uses **PlatformIO** as its build system (defined in `platformio.ini`).

### Base Platforms

| Base | Platform | Notes |
|------|----------|-------|
| `esp32_base` | `platformio/espressif32@6.11.0` | Standard ESP32 |
| `esp32c6_base` | Custom Espressif32 | Experimental |
| `nrf52_base` | `nordicnrf52` | BLE, LFS filesystem |
| `rp2040_base` | Raspberry Pi / earlephilhower | picotool upload |
| `stm32_base` | `platformio/ststm32@19.1.0` | STM32 Arduino Core |

### Dependencies

- **RadioLib** v7.6.0 — LoRa radio abstraction
- **Crypto** — Cryptography library
- **RTClib** — Real-time clock
- **CayenneLPP** — IoT data format (big-endian, exception in otherwise little-endian system)
- 25+ sensor libraries (for sensor variant)

### Default Radio Parameters (arduino_base)

```ini
; Source: platformio.ini
freq    = 869.618 MHz
bw      = 62.5 kHz
sf      = 8
```

> **Note:** The official docs list 869.525 MHz as the CLI default. The `platformio.ini` uses 869.618 MHz as the build default. Actual frequencies are configured via CLI or during flashing.

---

## Coding Conventions

> Source: [CONTRIBUTING.md](https://github.com/meshcore-dev/meshcore/blob/main/CONTRIBUTING.md)

- Two-space indentation
- `camelCase` for functions and variables
- `PascalCase` for class names
- `ALL_CAPS` for constants
- Lines kept under ~100 characters
- Avoid dynamic memory allocation outside setup phases
- Submit PRs to the `dev` branch
