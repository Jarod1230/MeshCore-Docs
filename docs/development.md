# Development Guide

> Source: [CONTRIBUTING.md](https://github.com/meshcore-dev/meshcore/blob/main/CONTRIBUTING.md), [README.md](https://github.com/meshcore-dev/meshcore/blob/main/README.md)

## Setting Up the Development Environment

### Prerequisites

- [Visual Studio Code](https://code.visualstudio.com/)
- [PlatformIO extension](https://platformio.org/install/ide?install=vscode)
- Git

### Clone and Open

```bash
git clone https://github.com/meshcore-dev/meshcore.git
cd meshcore
code .
```

PlatformIO will automatically download the required toolchains and dependencies from `platformio.ini`.

---

## Building Firmware

Open the PlatformIO sidebar in VS Code and select the environment for your target board. Environments are defined in `platformio.ini`.

```bash
# Using PlatformIO CLI
pio run -e <environment_name>

# Upload to device
pio run -e <environment_name> -t upload

# Serial monitor
pio device monitor --baud 115200
```

---

## Project Structure

```
meshcore/
├── src/           # Core library (Mesh, Dispatcher, Identity, Packet)
├── include/       # Shared headers
├── examples/      # Example firmware applications
├── boards/        # Board JSON definitions
├── variants/      # Platform-specific code
├── arch/          # Architecture-specific implementations
├── lib/           # Third-party libraries
├── docs/          # Documentation source (MkDocs)
└── platformio.ini # Build system configuration
```

---

## Code Style

> Source: [CONTRIBUTING.md](https://github.com/meshcore-dev/meshcore/blob/main/CONTRIBUTING.md)

- **Indentation:** 2 spaces (no tabs)
- **Functions/variables:** `camelCase`
- **Classes:** `PascalCase`
- **Constants:** `ALL_CAPS`
- **Line length:** ~100 characters max
- **Memory:** Avoid dynamic allocation (`new`, `malloc`) outside setup phases
- **Consistency:** "Consistency with existing code is more important than strict rules."

---

## Contributing

### Bug Reports

Use GitHub Issues with:
- Clear title
- Exact reproduction steps
- Board, IDE, and library versions
- Minimal code example

### Feature Requests

Open an issue with the `[Feature request]` prefix, explaining the use case and desired API behavior.

### Pull Requests

- Submit PRs to the **`dev` branch** (not `main`)
- One feature or fix per PR
- Use descriptive commit messages (e.g., `Fix I2C timeout handling on ESP32`)
- Reference related issues with keywords (`Fixes #123`)
- Update documentation and examples for API changes
- Include example sketches for new features

> **Tip:** Automated agents can add "🤖🤖" to PR titles for fast-tracked review.

---

## Building a Custom Application

MeshCore is a library — extend it by implementing virtual callbacks in your application:

```cpp
#include <Mesh.h>

class MyApp : public Mesh {
public:
  // Called when a direct message is received
  void onPeerDataRecv(Packet* pkt, Identity& sender) override {
    // Handle incoming direct message
  }

  // Called when a group/channel message is received
  void onGroupDataRecv(Packet* pkt, GroupChannel& channel) override {
    // Handle incoming group message
  }

  // Called when a trace packet arrives
  void onTraceRecv(Packet* pkt) override {
    // Handle trace / path information
  }

  // Called when an ACK is received
  void onAckRecv(Packet* pkt) override {
    // Handle acknowledgement
  }
};
```

### Setup Pattern

```cpp
MyApp mesh;
Radio radio;            // Implement for your hardware
PacketManager packets;
RTCClock clock;

void setup() {
  // Initialize hardware...
  mesh.begin(&radio, &packets, &clock);
}

void loop() {
  mesh.loop();
}
```

---

## Adding Board Support

Board support is defined in two places:

1. **`boards/<board_name>.json`** — Board hardware definition (pin mapping, radio parameters)
2. **`platformio.ini`** — Build environment configuration

For nRF52 boards requiring power management, override `initiateShutdown()` in your board class and provide a `PowerMgtConfig` struct.

---

## Documentation

The documentation lives in `docs/` and is built with [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/).

```bash
pip install mkdocs mkdocs-material
mkdocs serve    # Live-reload development server at http://127.0.0.1:8000
mkdocs build    # Build static site to ./site/
```

Pull requests to improve documentation are very welcome.

---

## Roadmap (as discussed in the project)

> Source: [README.md](https://github.com/meshcore-dev/meshcore/blob/main/README.md), [GitHub Discussions](https://github.com/meshcore-dev/meshcore/discussions)

Active areas of development and discussion:

- **Path quality and route selection improvements** (Discussion #2026-03-10)
- **Reticulum Network Stack as decentralized backhaul** (Discussion, 18 replies)
- **Static Huffman compression** for more efficient message encoding
- **Default Scope** — first implementation in v1.15.0
- **ACL additions and bridge mode standardization**
- **V2 protocol discussions** — potential future breaking changes
- **Repeaters offering known routes** to reduce cold-start flood traffic
- **Build version in advertisements**

For open issues and PRs: https://github.com/meshcore-dev/meshcore/issues

---

## Known Issues

> Source: [GitHub Issues](https://github.com/meshcore-dev/meshcore/issues?q=is%3Aopen+is%3Aissue+label%3Abug) (as of May 2026)

| Issue | Affected | Status |
|-------|----------|--------|
| Text input invisible in macOS Desktop app (#990) | macOS client | Open |
| Heltec Wireless Tracker repeater issue (#970) | Firmware | Open |
| Name input validation missing (#798) | Firmware | Open |
| Android app shows more heard repeaters than actual (#793) | Android client | Open |
| T-Deck Pro GPS config screen not accepting input (#669) | T-Deck firmware | Open |
| T-Echo battery display issue (#561) | T-Echo firmware | Open |
