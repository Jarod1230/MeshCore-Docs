# Version History

> Source: [GitHub Releases](https://github.com/meshcore-dev/meshcore/releases)

MeshCore releases separate firmware builds for each firmware type (Companion, Repeater, Room Server). Release tags follow the pattern `companion-v1.x.x`, `repeater-v1.x.x`, `room-server-v1.x.x`.

Builds are automated via GitHub Actions when version tags are pushed (see [`RELEASE.md`](https://github.com/meshcore-dev/meshcore/blob/main/RELEASE.md)).

---

## v1.15.0 — April 19, 2026

**Companion:** 2026-04-19 06:48 UTC (commit `dee3e26`)  
**Repeater:** 2026-04-19 03:08 UTC  
**Room Server:** 2026-04-19 03:07 UTC

### New Features

- **Default Scope support** — initial implementation
- **GROUP_DATA binary packet support** — new `GRP_DATA` (0x06) packet type
- **rxgain enabled by default** for most boards

### New Hardware Support

- Heltec V4.3
- Heltec nRF Tracker (T096)
- GAT562 devices
- Muzi Works R1 Neo

### Improvements

- Frequency range extended to 150 MHz
- GPS persistence fixes
- Duty cycle CLI commands added
- WiFi companion updates
- Xiao C3 bootloop resolved

### Bug Fixes

- BME680 sensor initialization corrected
- Battery read fix for Heltec Wireless Paper

---

## v1.14.1 — March 20, 2026

### New Hardware Support

- GAT562 30S Kit
- Mesh Tracker Pro

### Improvements

- GPS support expansion
- Power management enhancements
- Token bucket duty cycle enforcement

---

## v1.14.0 — March 6, 2026

### New Features

- **Multibyte path hash support** — configurable 1-, 2-, or 3-byte path hashes (`set path.hash.mode`)
- Radio AGC improvements

### Improvements

- Power optimization for multiple platforms

---

## v1.13.0 — February 15, 2026

### New Hardware Support

- T-Beam 1W
- M5 Stack C6

### Improvements

- nRF52 sleep optimizations
- Heltec V4 RX sensitivity improvements

---

## v1.10.x

### New Features

- **Region management system** — named geographic/logical areas with configurable flood permissions
  - Commands: `region load`, `region save`, `region allowf/denyf`, `region home`, `region default`, `region put/remove/list`

---

## Release Process

1. Developer pushes version tags: `companion-v1.x.x`, `repeater-v1.x.x`, `room-server-v1.x.x`
2. GitHub Actions automatically builds all firmware variants
3. A draft GitHub Release is created with the built binaries
4. Maintainer adds release notes and publishes the release

Multiple tags can be pushed simultaneously to the same commit for coordinated releases.

---

## Statistics (as of May 2026)

- Total releases: 85+
- Total commits: 2,707+
- Repository stars: ~2,700
- Forks: ~840
