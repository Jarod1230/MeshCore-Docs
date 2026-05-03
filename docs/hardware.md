# Supported Hardware

> Source: [`boards/` directory](https://github.com/meshcore-dev/meshcore/tree/main/boards), [`platformio.ini`](https://github.com/meshcore-dev/meshcore/blob/main/platformio.ini), Release Notes v1.15.0

MeshCore supports a wide range of LoRa-capable embedded boards based on ESP32, nRF52, RP2040, and STM32.

---

## Supported Platforms

### ESP32-based Boards

| Board | Notes |
|-------|-------|
| ESP32-S3-WROOM-1-N4 | Standard ESP32-S3 module |
| ESP32-S3-Zero | Compact ESP32-S3 board |
| T-Beam 1W | TTGO T-Beam with 1W PA (since v1.13.0) |
| T-Beam S3 Supreme | TTGO T-Beam S3 |
| T3 S3 v1.x | LilyGO T3S3 |
| T-Deck | LilyGO T-Deck with display and keyboard |
| T-Echo | LilyGO T-Echo |

### Heltec Boards

| Board | Notes |
|-------|-------|
| Heltec E213 | E-paper display |
| Heltec E290 | E-paper display |
| Heltec Mesh Pocket | Compact form factor |
| Heltec Mesh Solar | Solar-powered |
| Heltec T096 / nRF Tracker | nRF52-based (since v1.15.0) |
| Heltec T114 | nRF52, Phase 1 power management |
| Heltec T190 | — |
| Heltec Tracker V2 | GPS tracker |
| Heltec V4 | Improved RX sensitivity (since v1.13.0) |
| Heltec V4.3 | New in v1.15.0 |
| Heltec Wireless Paper | Battery fix in v1.15.0 |

### RAK Wireless Boards

| Board | Notes |
|-------|-------|
| RAK3172 | STM32-based |
| RAK3401 | — |
| RAK4631 | nRF52840, Phase 1 power management |

### Seeed Studio Boards

| Board | Notes |
|-------|-------|
| Seeed XIAO nRF52840 | Phase 1 power management |
| Seeed Wio Tracker L1 | GPS tracker |
| SenseCAP Solar | Solar-powered, Phase 1 power management |

### Other Boards

| Board | Manufacturer | Notes |
|-------|-------------|-------|
| Ebyte EoRA-S3 | Ebyte | ESP32-S3-based |
| GAT562 / GAT562 30S Kit | — | Since v1.14.1 / v1.15.0 |
| Keepteen LT1 | Keepteen | — |
| M5 Stack C6 | M5Stack | Since v1.13.0 |
| Mesh Tracker Pro | — | Since v1.14.1 |
| MeshTiny | — | Compact form factor |
| Minewsemi ME25LS01 | Minewsemi | — |
| Muzi Works R1 Neo | Muzi Works | New in v1.15.0 |
| Nano G2 Ultra | — | — |
| PromicRo nRF52840 | — | nRF52-based |
| Station G2 | — | — |
| ThinkNode M1, M3, M6 | ThinkNode | — |
| Tiny Relay | — | — |
| Tracker T1000-E | Seeed | LoRa tracker |

---

## Hardware Requirements

All boards must provide:

- **LoRa transceiver** (SX1262, SX1276, or similar — supported via RadioLib)
- **Sufficient flash/RAM** for the C++ runtime
- **Arduino framework support** (via PlatformIO)

---

## nRF52 Power Management (Phase 1)

> Source: [docs.meshcore.io/nrf52_power_management/](https://docs.meshcore.io/nrf52_power_management/)

Boards with full Phase 1 power management implementation:

- Seeed XIAO nRF52840
- RAK4631
- Heltec T114
- GAT562 Mesh Watch13
- SenseCAP Solar

### Features

- **Boot voltage protection:** Device will not boot if voltage is below the configured threshold (e.g., 3300 mV)
- **Voltage wake:** Device automatically wakes when voltage recovers or USB is connected (via LPCOMP and USB VBUS detection)
- **Shutdown reasons:** Four codes — `NONE (0x00)`, `LOW_VOLTAGE (0x4C)`, `USER (0x55)`, `BOOT_PROTECT (0x42)`
- **Early register capture:** Captures `RESETREAS` and `GPREGRET2` before system initialization

### CLI Queries

```
get pwrmgt.support    # Is power management supported?
get pwrmgt.source     # Current power source
get pwrmgt.bootreason # Boot/shutdown reason
get pwrmgt.bootmv     # Boot voltage in mV
```

### Planned (Phase 2)

- Runtime voltage monitoring
- Voltage state machine
- Configurable thresholds
- Load-shedding callbacks
- Extended sleep with periodic monitoring

---

## Supported Frequency Bands

> Source: [FAQ](https://docs.meshcore.io/faq/)

| Band | Regions |
|------|---------|
| 433 MHz | Asia, parts of Europe |
| 868 MHz | Europe (EU ISM band) |
| 915 MHz | USA, Australia, others |

---

## T-Deck Specifics

> Source: [FAQ](https://docs.meshcore.io/faq/)

- SD card: 16–32 GB, FAT32 format
- Sound customization via MP3 files
- Screenshot: Long-press the top-left corner
- GPS troubleshooting: See FAQ for specific configuration steps
- DFU mode: Firmware recovery guide in the FAQ
