# 👻 GhostSignal

> **A browser-based encrypted mesh network simulator using real cryptography.**  
> AES-256-GCM · ECDH P-256 · Store-and-Forward · Cover Traffic · Zero Dependencies

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
![Platform](https://img.shields.io/badge/platform-browser-blue)
![Crypto](https://img.shields.io/badge/crypto-Web%20Crypto%20API-brightgreen)
![Size](https://img.shields.io/badge/size-single%20file-orange)

---

## Overview

GhostSignal is a **single-file HTML prototype** that simulates a covert, resilient mesh radio network with **real end-to-end encryption** — no libraries, no backend, no build step. It runs entirely in the browser using the native **Web Crypto API**.

The prototype demonstrates the core principles behind encrypted mesh communication systems used in hostile or contested environments: forward secrecy, traffic analysis resistance, store-and-forward resilience, and cover traffic generation.

---

## ✨ Features

### 🔐 Cryptography (Real — Not Simulated)
| Feature | Detail |
|---|---|
| **Key Exchange** | ECDH P-256 — fresh ephemeral keypair generated **per message** |
| **Symmetric Encryption** | AES-256-GCM with 96-bit random IV (CSPRNG) |
| **Authentication** | 128-bit GCM auth tag appended to every ciphertext |
| **Forward Secrecy** | Session keys never reused — compromise of one message reveals nothing else |
| **No Key Transport** | Key material never crosses the network |

### 🕸️ Mesh Network
- **6-node topology** — 2 endpoints (ALPHA, FOXTROT) + 4 relays (BRAVO, CHARLIE, DELTA, ECHO)
- **Broadcast delivery** — all nodes receive every packet; only the addressee's private key can decrypt
- **Fixed routing** — `ALPHA → CHARLIE → DELTA → FOXTROT` (and reverse)
- **Node toggle** — take any relay offline to observe fault behaviour
- **Visual SVG network** with animated packet traversal

### 🛡️ Covert Features
| Feature | Implementation |
|---|---|
| **Packet Padding** | All payloads padded to 256-byte block boundaries — uniform wire size |
| **Timing Jitter** | Random ±150ms delay injected at each hop |
| **Cover Traffic** | Fake encrypted packets generated on demand to obscure real traffic patterns |
| **Frequency Hopping** | Simulated channel hopping across 2.4 GHz / 5 GHz bands (CH 6–165) |
| **Traffic Analysis Resistance Score** | Live metric showing how well cover traffic is masking real comms |

### 📦 Store-and-Forward (S&F)
- If a relay node is **offline**, packets are queued at that node
- On reconnect, all queued packets are automatically delivered
- Visual badge on the SVG node shows queue depth

### 🔬 Live Observability
| Panel | What it Shows |
|---|---|
| **Operation Ticker** | Real-time T+ms timestamps for every crypto step as it happens |
| **Node SVG Overlays** | Per-node live status badges: `KEYGEN`, `ENC ▶`, `MAC ERR`, `DEC ▶`, `QUEUED` |
| **Hop Analysis Table** | Per-hop breakdown: node, role, operation, result (OK / FAIL / QUEUE) |
| **Packet Anatomy** | Visual wire-format bar: `[IV 12B][CIPHERTEXT][PADDING][TAG 16B]` |
| **Adversary View** | What a passive eavesdropper intercepts — indistinguishable 256B blobs |
| **Crypto Tab** | Live ECDH public key, session key, IV, ciphertext, auth tag, decrypted text |

---

## 🚀 Quick Start

No installation. No dependencies. No server.

```bash
# Clone the repo
git clone https://github.com/yourname/ghostsignal.git
cd ghostsignal

# Open directly in your browser
start ghost_signal_prototype.html   # Windows
open ghost_signal_prototype.html    # macOS
xdg-open ghost_signal_prototype.html # Linux
```

> ⚠️ Requires a **modern browser** with Web Crypto API support (Chrome 37+, Firefox 34+, Edge 79+, Safari 11+).  
> Must be served from `localhost` or `https://` for Web Crypto to be available — or open as a local file (`file://`) which also works.

---

## 🧱 Architecture

```
┌─────────────────────────────────────────────────────────┐
│                      MESH TOPOLOGY                      │
│                                                         │
│   ALPHA ──── BRAVO ──── DELTA ──── FOXTROT              │
│  (EP)    \   (RLY)   /  (RLY)   /  (EP)                │
│           CHARLIE ── ECHO                               │
│           (RLY)      (RLY)                              │
│                                                         │
│  Route: ALPHA → CHARLIE → DELTA → FOXTROT               │
└─────────────────────────────────────────────────────────┘
```

```
SEND PIPELINE

[1] ALPHA: genKP() x2          → ECDH P-256 ephemeral keypairs
[2] ALPHA: derAES(priv, pub)   → AES-256 session key (ECDH shared secret)
[3] ALPHA: getRandomValues(12) → 96-bit IV
[4] ALPHA: AES-GCM.encrypt()   → ciphertext + 128-bit auth tag
[5] ALPHA: pad to 256B blocks  → uniform wire size
[6] ALPHA: broadcast           → all nodes receive
       │
       ├─ CHARLIE: GCM verify → FAIL (mac mismatch) → discard
       ├─ DELTA:   GCM verify → FAIL (mac mismatch) → discard
       └─ FOXTROT: GCM verify → OK  → AES-GCM.decrypt() → plaintext
```

---

## 📡 Tabs Reference

| Tab | Purpose |
|---|---|
| **COMPOSE** | Select sender/receiver, write plaintext, send |
| **PACKET LOG** | Chronological log of all encrypted, cover, and decrypted packets |
| **CRYPTO** | Live display of ECDH public key, session key, IV, ciphertext, auth tag |
| **ANATOMY** | Visual packet structure with byte counts and raw hex values |
| **ADVERSARY** | Passive observer view — traffic analysis resistance score |
| **NODES** | Node status, online/offline toggle, network statistics |

---

## 🔧 Configuration (in-code)

All relevant constants are at the top of the `<script>` block:

```js
// Network nodes
const N = [
  {id:0, name:'ALPHA',   role:'endpoint', x:52,  y:52,  col:'#e76f51', on:true, q:[]},
  {id:5, name:'FOXTROT', role:'endpoint', x:320, y:252, col:'#e76f51', on:true, q:[]},
  // ... relay nodes ...
];

// Edges (which nodes are connected)
const E = [[0,1],[0,2],[1,2],[1,3],[2,3],[2,4],[3,4],[3,5],[4,5]];

// Fixed routing table
const ROUTES = {'0-5': [0,2,3,5], '5-0': [5,3,2,0]};

// Frequency hopping channel list
const CHANNELS = [6,11,36,40,44,47,100,104,140,149,153,157,161,165];
```

To add more nodes or routes, extend `N`, `E`, and `ROUTES`.

---

## 🛡️ Security Model

### What This Demonstrates
- **End-to-end encryption** with per-message ephemeral keys
- **Relay nodes cannot read traffic** — they receive ciphertext and fail GCM auth
- **Traffic analysis resistance** through uniform packet size and timing jitter
- **Cover traffic** to hide communication patterns from passive adversaries
- **Store-and-forward** resilience against intermittent node availability

### What This Does NOT Provide
- ❌ Real radio / RF transmission
- ❌ Authenticated node identity (no PKI or certificate chain)
- ❌ Protection against active adversaries modifying packets
- ❌ Key revocation
- ❌ Multi-path / onion routing anonymity

This is a **prototype / educational tool** — not production-grade secure communications software.

---

## 🗂️ File Structure

```
GhostSignal Prototype/
└── ghost_signal_prototype.html   # Everything — HTML, CSS, JS in one file
└── README.md                     # This file
```

The entire prototype is self-contained in a single HTML file (~500 lines) with no external dependencies.

---

## 🔬 How the Crypto Actually Works

```
Key Exchange
────────────
Sender generates TWO ephemeral ECDH P-256 keypairs (kp1, kp2).
Session key = ECDH(kp1.private, kp2.public)     ← shared secret
The public keys are not transmitted — they are ephemeral and discarded.

Encryption
──────────
IV  = crypto.getRandomValues(12 bytes)   ← 96-bit nonce, NEVER reused
CT  = AES-GCM.encrypt(key, IV, plaintext)
TAG = last 16 bytes of CT                ← 128-bit GCM auth tag
Wire= IV ‖ CT ‖ PADDING                  ← padded to 256B boundary

Decryption (at recipient only)
───────────────────────────────
AES-GCM.decrypt(key, IV, CT)
→ GCM verifies auth tag internally
→ If tag mismatch: throws exception (relay nodes always hit this)
→ If tag valid: returns plaintext
```

---

## 🤝 Contributing

Pull requests welcome. Ideas for extension:
- [ ] Onion / multi-path routing
- [ ] Node authentication via ECDSA signatures
- [ ] Real-time signal strength simulation
- [ ] Configurable network topology editor
- [ ] Packet replay attack demo
- [ ] Dark / stealth mode (no visual feedback, CLI-style only)

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.

---

<div align="center">
  <sub>Built as a cryptography & mesh networking educational prototype.</sub><br>
  <sub>All encryption is performed client-side via the browser's native <a href="https://developer.mozilla.org/en-US/docs/Web/API/Web_Crypto_API">Web Crypto API</a>.</sub>
</div>
