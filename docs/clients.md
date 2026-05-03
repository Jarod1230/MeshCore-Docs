# Client Applications & SDKs

> Source: [README.md](https://github.com/meshcore-dev/meshcore/blob/main/README.md), [FAQ](https://docs.meshcore.io/faq/)

MeshCore Companion Radio firmware exposes the [Companion Protocol](companion-protocol.md) over BLE, USB Serial, and WiFi. These clients implement that protocol.

---

## Official / Community Clients

### Mobile & Web Apps

| Platform | Name | Link |
|----------|------|------|
| Web | MeshCore Web App | https://app.meshcore.nz |
| Android | MeshCore Android | Google Play Store |
| iOS | MeshCore iOS | Apple App Store |
| macOS Desktop | MeshCore Desktop | Available (known issue: text input invisible in public/channel chats on macOS — see #990) |

### Developer SDKs

| Language | Name | Author | Link |
|----------|------|--------|------|
| Node.js | meshcore.js | Liam Cottle | https://github.com/liamcottle/meshcore.js |
| Python | meshcore-cli | fdlamotte | https://github.com/fdlamotte/meshcore-cli |

---

## Companion Protocol Connection Types

| Type | Interface | Use Case |
|------|-----------|----------|
| BLE | Bluetooth Low Energy (NUS profile) | Mobile apps, tablets |
| USB Serial | 115200 baud, 8N1 | Desktop apps, developer tools |
| WiFi | Local network | Web clients |

See [companion-protocol.md](companion-protocol.md) for the full protocol specification.

---

## Flasher Tool

The **MeshCore Flasher** allows non-technical users to flash firmware to supported devices directly from a web browser:

- **URL:** https://meshcore.io/flasher
- **Supported boards:** All officially supported MeshCore boards
- **Requirements:** WebSerial-compatible browser (Chrome/Edge), USB connection

---

## Repeater & Room Server Configuration

Repeaters and Room Servers have no display or UI. They are configured via:

1. **Serial CLI:** Connect at 115200 baud via USB
2. **Companion app admin interface:** Connect the app to the device and use the admin panel (requires admin password)

Default admin password: `password`
Default guest password: `hello`
