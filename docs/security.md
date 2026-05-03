# Security Model & Cryptography

> Source: [`src/Identity.h`](https://github.com/meshcore-dev/meshcore/blob/main/src/Identity.h), [`src/MeshCore.h`](https://github.com/meshcore-dev/meshcore/blob/main/src/MeshCore.h), [docs.meshcore.io/kiss_modem_protocol/](https://docs.meshcore.io/kiss_modem_protocol/)

## Overview

MeshCore uses modern asymmetric cryptography to provide authentication and end-to-end encryption for direct messages, while group/channel messages use shared symmetric keys.

---

## Cryptographic Algorithms

| Function | Algorithm | Key Size |
|----------|-----------|----------|
| Node identity | Ed25519 | 32-byte public key, 64-byte private key |
| Digital signatures | Ed25519 | 64-byte signature |
| Key exchange | X25519 (ECDH) | 32-byte shared secret |
| Message encryption | AES-128 | 16-byte (128-bit) key |
| Message authentication | HMAC-SHA256 | 2-byte MAC in packet |
| Hashing | SHA-256 | 32-byte digest |
| Channel key derivation | SHA-256 (first 16 bytes) | 16-byte channel key |

> **Note:** Ed25519 keys are "transposed" to X25519 format for the ECDH key exchange. This is a known technique (see [RFC 7748](https://tools.ietf.org/html/rfc7748)) that allows reusing Ed25519 key material for Diffie-Hellman operations.

---

## Key Constants

> Source: [`src/MeshCore.h`](https://github.com/meshcore-dev/meshcore/blob/main/src/MeshCore.h)

```cpp
PUB_KEY_SIZE     = 32   // Ed25519 public key bytes
PRV_KEY_SIZE     = 64   // Ed25519 private key bytes (contains both keys)
SEED_SIZE        = 32   // Key generation seed
SIGNATURE_SIZE   = 64   // Ed25519 signature bytes
CIPHER_KEY_SIZE  = 16   // AES-128 key bytes
CIPHER_BLOCK_SIZE= 16   // AES block size bytes
CIPHER_MAC_SIZE  = 2    // Packet HMAC truncated to 2 bytes
```

---

## Node Identity

Each MeshCore node has a unique **Ed25519 key pair** stored in flash:

- **Public key (32 bytes):** Broadcast in advertisements; used by other nodes for identity verification and key exchange
- **Private key (64 bytes):** Never transmitted; used for signing and deriving shared secrets

The `LocalIdentity` class (in `src/Identity.h`) represents the local device's key pair:

```cpp
// Sign data with the device's private key
void sign(const uint8_t* msg, size_t len, uint8_t* sig_out);

// Derive a shared secret with a peer using ECDH
void calcSharedSecret(const Identity& peer, uint8_t* secret_out);
```

The private key can be set manually via serial CLI (admin access only):
```
get/set prv.key    # 64 hex characters, serial only
get public.key     # Display current public key
```

---

## Direct Message Encryption

Direct messages between two nodes use **ECDH + AES-128**:

1. Both nodes exchange public keys via advertisements (`ADVERT` packets)
2. Each node independently derives the same shared secret using X25519 ECDH
3. The shared secret is used as the AES-128 encryption key
4. Each message is encrypted and authenticated with a 2-byte HMAC-SHA256 truncated MAC

This provides **forward secrecy** at the session level and **end-to-end encryption** — intermediate repeater nodes cannot read message contents.

---

## Group / Channel Encryption

Group channels use **pre-shared symmetric keys**:

| Channel Type | Key Source |
|-------------|-----------|
| Public | Fixed 16-byte key (same for all public channels) |
| Hashtag `#name` | First 16 bytes of `SHA256(channel_name)` |
| Private | Randomly generated 16-byte secret, shared out-of-band |

Private channel secrets are shared via QR codes or manual entry:
```
meshcore://channel/add?name=MyChannel&secret=8b3387e9c5cdea6ac9e5edbaa115cd72
```

Group messages use the `GRP_TXT` (0x05) or `GRP_DATA` (0x06) packet types with the channel hash embedded in the payload. The channel hash acts as a routing identifier — only nodes with the matching key can decrypt the content.

---

## Node Advertisements

Advertisements (`ADVERT` — payload type 0x04) contain:

- **Public key** (32 bytes) — node's Ed25519 identity
- **Unix timestamp** (4 bytes)
- **Ed25519 signature** (64 bytes) — proves key ownership
- **Optional data:** GPS coordinates, feature flags, node name

Other nodes verify the signature before trusting the advertisement data. Advertisements are broadcast periodically (configurable: `set flood.advert.interval` and `set advert.interval`) and also on demand (`advert` command).

---

## Access Control (ACL)

MeshCore implements a simple permission system for connected clients:

| Level | Code | Permissions |
|-------|------|-------------|
| Guest | `0` | Read-only with guest password |
| Read-only | `1` | Read with user authentication |
| Read-write | `2` | Read + send messages |
| Admin | `3` | Full access including configuration |

```bash
setperm <pubkey> <0|1|2|3>    # Assign permission to a public key
get acl                        # View current ACL (serial only)
get/set allow.read.only        # Allow read-only clients: on/off
```

**Default credentials:**
- Admin password: `password`
- Guest password: `hello`

> **Security note:** Change the default admin password after first setup.

---

## Anonymous Requests

The `ANON_REQ` (0x07) packet type allows sending requests without revealing the sender's persistent identity. It uses an **ephemeral key pair** generated for each request:

- Sender generates a one-time X25519 key pair
- Includes the ephemeral public key in the packet
- Recipient derives the shared secret and decrypts the payload
- No link to the sender's persistent identity

---

## Path Privacy

Path tracking in MeshCore uses **truncated node hashes** rather than full public keys:

- Default: 1-byte hash per hop (low overhead, lower uniqueness)
- Optional: 2-byte or 3-byte hashes (better network analysis, more overhead)

Configure via: `set path.hash.mode 0|1|2`

This trades off path analysis capability against packet overhead and node privacy.

---

## Known Limitations

- The 2-byte HMAC-MAC (`CIPHER_MAC_SIZE = 2`) provides limited collision resistance. It is designed for resource-constrained LoRa packets (max 255 bytes) and is not equivalent to a full cryptographic MAC.
- Group channel security depends entirely on the secrecy of the shared key. There is no forward secrecy for group channels.
- The public channel uses a fixed key known to all MeshCore nodes — it provides no confidentiality.
