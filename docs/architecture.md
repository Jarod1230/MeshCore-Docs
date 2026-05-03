# System Architecture

> Source: [`src/MeshCore.h`](https://github.com/meshcore-dev/meshcore/blob/main/src/MeshCore.h), [`src/Identity.h`](https://github.com/meshcore-dev/meshcore/blob/main/src/Identity.h), [`src/Dispatcher.h`](https://github.com/meshcore-dev/meshcore/blob/main/src/Dispatcher.h), [`src/Mesh.h`](https://github.com/meshcore-dev/meshcore/blob/main/src/Mesh.h), [`platformio.ini`](https://github.com/meshcore-dev/meshcore/blob/main/platformio.ini)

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

```
meshcore/
├── src/                    # Core library
│   ├── MeshCore.h          # Constants, MainBoard, RTCClock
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
└── platformio.ini          # Build system configuration
```

---

## Core Classes

### `MainBoard` ([src/MeshCore.h:44](https://github.com/meshcore-dev/meshcore/blob/main/src/MeshCore.h#L44))

Abstract interface for all hardware boards. Every board variant must implement the pure-virtual methods.

```cpp
// src/MeshCore.h:44–69
class MainBoard {
public:
  virtual uint16_t getBattMilliVolts() = 0;              // :46
  virtual float getMCUTemperature() { return NAN; }      // :47
  virtual const char* getManufacturerName() const = 0;   // :50
  virtual void reboot() = 0;                             // :53
  virtual void powerOff() { }                            // :54
  virtual void sleep(uint32_t secs) { }                  // :55
  virtual uint32_t getGpio() { return 0; }               // :56
  virtual void setGpio(uint32_t values) {}               // :57
  virtual uint8_t getStartupReason() const = 0;          // :58
  virtual bool startOTAUpdate(const char* id, char reply[]); // :60

  // Power management (boards with power mgmt override these)
  virtual bool isExternalPowered() { return false; }     // :63
  virtual uint16_t getBootVoltage() { return 0; }        // :64
  virtual uint8_t getShutdownReason() const { return 0;} // :67
};
```

Startup reason codes ([src/MeshCore.h:41–42](https://github.com/meshcore-dev/meshcore/blob/main/src/MeshCore.h#L41)):
```cpp
#define BD_STARTUP_NORMAL     0   // src/MeshCore.h:41
#define BD_STARTUP_RX_PACKET  1   // src/MeshCore.h:42
```

---

### `RTCClock` ([src/MeshCore.h:74](https://github.com/meshcore-dev/meshcore/blob/main/src/MeshCore.h#L74))

Real-time clock abstraction. Comment: *"An abstraction of the device's Realtime Clock."*

```cpp
// src/MeshCore.h:74–102
class RTCClock {
public:
  virtual uint32_t getCurrentTime() = 0;       // :83 — UNIX epoch seconds
  virtual void setCurrentTime(uint32_t time) = 0; // :88
  virtual void tick() { }                      // :93 — periodic update hook

  uint32_t getCurrentTimeUnique() { ... }      // :95 — monotonically increasing
};
```

---

### `MillisecondClock` ([src/Dispatcher.h:14](https://github.com/meshcore-dev/meshcore/blob/main/src/Dispatcher.h#L14))

Abstraction for the local volatile millisecond clock.

```cpp
// src/Dispatcher.h:14–17
class MillisecondClock {
public:
  virtual unsigned long getMillis() = 0;  // :16
};
```

---

### `Radio` ([src/Dispatcher.h:22](https://github.com/meshcore-dev/meshcore/blob/main/src/Dispatcher.h#L22))

Abstracts the radio module (RadioLib-based). Comment: *"Abstraction of this device's packet radio."*

```cpp
// src/Dispatcher.h:22–79
class Radio {
public:
  virtual int recvRaw(uint8_t* bytes, int sz) = 0;          // :32
  virtual uint32_t getEstAirtimeFor(int len_bytes) = 0;     // :37
  virtual bool startSendRaw(const uint8_t* bytes, int len) = 0; // :47
  virtual bool isSendComplete() = 0;                         // :52
  virtual void onSendFinished() = 0;                         // :57
  virtual void loop() { }                                    // :62
  virtual int getNoiseFloor() const { return 0; }            // :64
  virtual void triggerNoiseFloorCalibrate(int threshold) { } // :66
  virtual void resetAGC() { }                                // :68
  virtual bool isInRecvMode() const = 0;                     // :70
  virtual float getLastRSSI() const { return 0; }            // :77
  virtual float getLastSNR() const { return 0; }             // :78
};
```

---

### `PacketManager` ([src/Dispatcher.h:85](https://github.com/meshcore-dev/meshcore/blob/main/src/Dispatcher.h#L85))

Manages packet pools and queues. Comment: *"An abstraction for managing instances of Packets (eg. in a static pool), and for managing the outbound packet queue."*

```cpp
// src/Dispatcher.h:85–99
class PacketManager {
public:
  virtual Packet* allocNew() = 0;                                          // :87
  virtual void free(Packet* packet) = 0;                                   // :88
  virtual void queueOutbound(Packet* p, uint8_t priority, uint32_t when) = 0; // :90
  virtual Packet* getNextOutbound(uint32_t now) = 0;                       // :91
  virtual int getOutboundCount(uint32_t now) const = 0;                    // :92
  virtual int getFreeCount() const = 0;                                    // :94
  virtual void queueInbound(Packet* packet, uint32_t scheduled_for) = 0;   // :97
  virtual Packet* getNextInbound(uint32_t now) = 0;                        // :98
};
```

---

### `Dispatcher` ([src/Dispatcher.h:116](https://github.com/meshcore-dev/meshcore/blob/main/src/Dispatcher.h#L116))

Comment: *"The low-level task that manages detecting incoming Packets, and the queueing and scheduling of outbound Packets."*

```cpp
// src/Dispatcher.h:172–190
public:
  void begin();                                                        // :173
  void loop();                                                         // :174
  Packet* obtainNewPacket();                                           // :176
  void sendPacket(Packet* packet, uint8_t priority, uint32_t delay=0); // :178
  unsigned long getTotalAirTime() const;                               // :180
  unsigned long getRemainingTxBudget() const;                          // :182
  uint32_t getNumSentFlood() const;                                    // :183
  uint32_t getNumSentDirect() const;                                   // :184
  uint32_t getNumRecvFlood() const;                                    // :185
  uint32_t getNumRecvDirect() const;                                   // :186
  void resetStats();                                                   // :187
```

Duty-cycle window default: **3600000 ms (1 hour)** — ([src/Dispatcher.h:153](https://github.com/meshcore-dev/meshcore/blob/main/src/Dispatcher.h#L153) and [src/Dispatcher.h:170](https://github.com/meshcore-dev/meshcore/blob/main/src/Dispatcher.h#L170))

---

### `GroupChannel` ([src/Mesh.h:7](https://github.com/meshcore-dev/meshcore/blob/main/src/Mesh.h#L7))

```cpp
// src/Mesh.h:7–11
class GroupChannel {
public:
  uint8_t hash[PATH_HASH_SIZE];  // :9 — channel identifier
  uint8_t secret[PUB_KEY_SIZE];  // :10 — 32-byte AES key material
};
```

---

### `MeshTables` ([src/Mesh.h:16](https://github.com/meshcore-dev/meshcore/blob/main/src/Mesh.h#L16))

Deduplication table. Comment: *"An abstraction of the data tables needed to be maintained."*

```cpp
// src/Mesh.h:16–20
class MeshTables {
public:
  virtual bool hasSeen(const Packet* packet) = 0;   // :18
  virtual void clear(const Packet* packet) = 0;     // :19
};
```

---

### `Mesh` ([src/Mesh.h:26](https://github.com/meshcore-dev/meshcore/blob/main/src/Mesh.h#L26)) — inherits from `Dispatcher`

Comment: *"The next layer in the basic Dispatcher task, Mesh recognises the particular Payload TYPES, and provides virtual methods for sub-classes on handling incoming, and also preparing outbound Packets."*

**Public member:** `LocalIdentity self_id` — the node's own key pair ([src/Mesh.h:179](https://github.com/meshcore-dev/meshcore/blob/main/src/Mesh.h#L179))

#### Packet creation methods

```cpp
// src/Mesh.h:184–194
Packet* createAdvert(const LocalIdentity& id, const uint8_t* app_data, size_t len); // :184
Packet* createDatagram(uint8_t type, const Identity& dest, ...);                    // :185
Packet* createAnonDatagram(uint8_t type, const LocalIdentity& sender, ...);         // :186
Packet* createGroupDatagram(uint8_t type, const GroupChannel& channel, ...);        // :187
Packet* createAck(uint32_t ack_crc);                                                // :188
Packet* createMultiAck(uint32_t ack_crc, uint8_t remaining);                        // :189
Packet* createPathReturn(...);                                                       // :190–191
Packet* createRawData(const uint8_t* data, size_t len);                             // :192
Packet* createTrace(uint32_t tag, uint32_t auth_code, uint8_t flags = 0);           // :193
Packet* createControlData(const uint8_t* data, size_t len);                         // :194
```

#### Send methods

```cpp
// src/Mesh.h:199–221
void sendFlood(Packet* packet, uint32_t delay_millis=0, uint8_t path_hash_size=1); // :199
void sendFlood(Packet* packet, uint16_t* transport_codes, ...);                    // :205
void sendDirect(Packet* packet, const uint8_t* path, uint8_t path_len, ...);       // :210
void sendZeroHop(Packet* packet, uint32_t delay_millis=0);                         // :215
void sendZeroHop(Packet* packet, uint16_t* transport_codes, ...);                  // :221
```

#### Virtual callbacks (override in application)

```cpp
// src/Mesh.h (all virtual, default empty implementation)
virtual void onPeerDataRecv(Packet*, uint8_t type, int sender_idx,
  const uint8_t* secret, uint8_t* data, size_t len) { }      // :94
virtual void onTraceRecv(Packet*, uint32_t tag, uint32_t auth_code,
  uint8_t flags, const uint8_t* path_snrs, ...) { }          // :106
virtual void onAdvertRecv(Packet*, const Identity& id,
  uint32_t timestamp, const uint8_t* app_data, size_t len) { } // :121
virtual void onAnonDataRecv(Packet*, const uint8_t* secret,
  const Identity& sender, uint8_t* data, size_t len) { }     // :129
virtual void onPathRecv(Packet*, Identity& sender,
  uint8_t* path, uint8_t path_len, ...) { }                  // :135
virtual void onControlDataRecv(Packet* packet) { }           // :140
virtual void onRawDataRecv(Packet* packet) { }               // :145
virtual void onGroupDataRecv(Packet*, uint8_t type,
  const GroupChannel& channel, uint8_t* data, size_t len) { } // :160
virtual void onAckRecv(Packet* packet, uint32_t ack_crc) { } // :166
```

---

### `Identity` ([src/Identity.h:11](https://github.com/meshcore-dev/meshcore/blob/main/src/Identity.h#L11))

Comment: *"An identity in the mesh, with given Ed25519 public key, ie. a party whose signatures can be VERIFIED."*

```cpp
// src/Identity.h:11–49
class Identity {
public:
  uint8_t pub_key[PUB_KEY_SIZE];  // :13 — 32 bytes

  bool verify(const uint8_t* sig, const uint8_t* message,
    int msg_len) const;           // :41 — Ed25519 signature verification
  bool matches(const Identity& other) const; // :43
};
```

---

### `LocalIdentity` ([src/Identity.h:54](https://github.com/meshcore-dev/meshcore/blob/main/src/Identity.h#L54))

Comment: *"An Identity generated on THIS device, ie. with public/private Ed25519 key pair being on this device."*

```cpp
// src/Identity.h:54–95
class LocalIdentity : public Identity {
  uint8_t prv_key[PRV_KEY_SIZE];  // :55 — 64 bytes, private

  void sign(uint8_t* sig, const uint8_t* message, int msg_len) const; // :67
  // Comment: "ECDH key exchange, with Ed25519 public key transposed to Ex25519"
  void calcSharedSecret(uint8_t* secret, const Identity& other) const; // :74
  void calcSharedSecret(uint8_t* secret, const uint8_t* other_pub_key) const; // :81
  static bool validatePrivateKey(const uint8_t prv[64]);               // :88
};
```

---

## Important Constants

> Source: [`src/MeshCore.h:6–22`](https://github.com/meshcore-dev/meshcore/blob/main/src/MeshCore.h#L6)

| Constant | Value | Line | Description |
|----------|-------|------|-------------|
| `MAX_HASH_SIZE` | `8` | [L6](https://github.com/meshcore-dev/meshcore/blob/main/src/MeshCore.h#L6) | Maximum hash size in bytes |
| `PUB_KEY_SIZE` | `32` | [L7](https://github.com/meshcore-dev/meshcore/blob/main/src/MeshCore.h#L7) | Ed25519 public key bytes |
| `PRV_KEY_SIZE` | `64` | [L8](https://github.com/meshcore-dev/meshcore/blob/main/src/MeshCore.h#L8) | Ed25519 private key bytes |
| `SEED_SIZE` | `32` | [L9](https://github.com/meshcore-dev/meshcore/blob/main/src/MeshCore.h#L9) | Key generation seed bytes |
| `SIGNATURE_SIZE` | `64` | [L10](https://github.com/meshcore-dev/meshcore/blob/main/src/MeshCore.h#L10) | Ed25519 signature bytes |
| `MAX_ADVERT_DATA_SIZE` | `32` | [L11](https://github.com/meshcore-dev/meshcore/blob/main/src/MeshCore.h#L11) | Max advert payload bytes |
| `CIPHER_KEY_SIZE` | `16` | [L12](https://github.com/meshcore-dev/meshcore/blob/main/src/MeshCore.h#L12) | AES-128 key bytes |
| `CIPHER_BLOCK_SIZE` | `16` | [L13](https://github.com/meshcore-dev/meshcore/blob/main/src/MeshCore.h#L13) | AES block size bytes |
| `CIPHER_MAC_SIZE` | `2` | [L16](https://github.com/meshcore-dev/meshcore/blob/main/src/MeshCore.h#L16) | HMAC truncated to 2 bytes (comment: "V1") |
| `PATH_HASH_SIZE` | `1` | [L17](https://github.com/meshcore-dev/meshcore/blob/main/src/MeshCore.h#L17) | Default path hash size (V1) |
| `MAX_PACKET_PAYLOAD` | `184` | [L19](https://github.com/meshcore-dev/meshcore/blob/main/src/MeshCore.h#L19) | Max payload bytes |
| `MAX_GROUP_DATA_LENGTH` | `165` | [L20](https://github.com/meshcore-dev/meshcore/blob/main/src/MeshCore.h#L20) | `MAX_PACKET_PAYLOAD - CIPHER_BLOCK_SIZE - 3` |
| `MAX_PATH_SIZE` | `64` | [L21](https://github.com/meshcore-dev/meshcore/blob/main/src/MeshCore.h#L21) | Max path bytes |
| `MAX_TRANS_UNIT` | `255` | [L22](https://github.com/meshcore-dev/meshcore/blob/main/src/MeshCore.h#L22) | LoRa MTU (max transmission unit) |

---

## Build System

MeshCore uses **PlatformIO** as its build system (`platformio.ini`).

### Base Platforms

| Base env | Platform | Line |
|----------|----------|------|
| `arduino_base` | Arduino framework | [L16](https://github.com/meshcore-dev/meshcore/blob/main/platformio.ini#L16) |
| `esp32_base` | `platformio/espressif32@6.11.0` | [L57–59](https://github.com/meshcore-dev/meshcore/blob/main/platformio.ini#L57) |
| `esp32c6_base` | Custom Espressif32 (experimental) | [L73–76](https://github.com/meshcore-dev/meshcore/blob/main/platformio.ini#L73) |
| `nrf52_base` | `nordicnrf52` + `framework-arduinoadafruitnrf52@1.10700.0` | [L80–84](https://github.com/meshcore-dev/meshcore/blob/main/platformio.ini#L80) |
| `rp2040_base` | `platform-raspberrypi` / earlephilhower | [L97–101](https://github.com/meshcore-dev/meshcore/blob/main/platformio.ini#L97) |
| `stm32_base` | `platformio/ststm32@19.1.0` + STM32 Core 2.10.1 | [L107–110](https://github.com/meshcore-dev/meshcore/blob/main/platformio.ini#L107) |

### Core Dependencies ([platformio.ini:19–26](https://github.com/meshcore-dev/meshcore/blob/main/platformio.ini#L19))

```ini
jgromes/RadioLib @ ^7.6.0          ; L22 — LoRa radio abstraction
rweather/Crypto @ ^0.4.0           ; L23 — Cryptography
adafruit/RTClib @ ^2.1.3           ; L24 — Real-time clock
melopero/Melopero RV3028 @ ^1.1.0  ; L25 — RTC chip support
electroniccats/CayenneLPP @ 1.6.1  ; L26 — IoT data format (big-endian)
```

### Default Radio Parameters ([platformio.ini:28–30](https://github.com/meshcore-dev/meshcore/blob/main/platformio.ini#L28))

```ini
-D LORA_FREQ=869.618   ; L28
-D LORA_BW=62.5        ; L29
-D LORA_SF=8           ; L30
```

> **Note:** The CLI default shown in the official docs is 869.525 MHz / 250 kHz BW / SF11. The `platformio.ini` build default of 869.618 / 62.5 / SF8 is a compile-time default that gets overridden by the variant's configuration and user CLI settings.

### Private Key Import/Export Flags ([platformio.ini:32–33](https://github.com/meshcore-dev/meshcore/blob/main/platformio.ini#L32))

```ini
-D ENABLE_PRIVATE_KEY_IMPORT=1   ; L32 — NOTE: comment out for more secure firmware
-D ENABLE_PRIVATE_KEY_EXPORT=1   ; L33
```

---

## Coding Conventions

> Source: [CONTRIBUTING.md](https://github.com/meshcore-dev/meshcore/blob/main/CONTRIBUTING.md)

- Two-space indentation
- `camelCase` for functions and variables
- `PascalCase` for class names
- `ALL_CAPS` for constants
- Lines kept under ~100 characters
- Avoid dynamic allocation (`new`, `malloc`) outside setup phases
- Submit PRs to the **`dev` branch**
