# 🛡️ Aegis DNS (`aegis-dist`) — Official Distribution & Verification Hub

> **Microsecond Authoritative & Defensive Sinkhole DNS Daemon, RFC 2308 Topology-Aware Filter & Mirage Deception Engine**  
> *Zero cloud dependencies • Pure safe Rust • Musl static standalone binary • 100% Adversarial TDD Tested*

[![Release](https://img.shields.io/badge/Release-v0.5.1-brightgreen.svg)](https://github.com/rmediatech/aegis-dist/releases/tag/v0.5.1)
[![Sovereign Lineage: 4E428019A109578B](https://img.shields.io/badge/lineage-4E428019A109578B-00e5ff.svg)](https://rmediatech.com)
[![Standard: SOVEREIGN-SIBLING-01](https://img.shields.io/badge/standard-SOVEREIGN--SIBLING--01-green.svg)](https://rmediatech.com)
[![Downloads](https://img.shields.io/badge/Downloads-rmediatech.com%2Fdownloads-blue.svg)](https://rmediatech.com/downloads)
[![Reality Crucible](https://img.shields.io/badge/Reality%20Crucible-60%2F60%20Passed%20(100%25)-brightgreen.svg)](#)
[![Platform](https://img.shields.io/badge/Platform-Linux%20%7C%20Windows-blue.svg)](#)
[![Multi-OS Binaries](https://img.shields.io/badge/Multi--OS%20Binaries-Linux%20%26%20Windows-blueviolet.svg)](#)
[![Provenance](https://img.shields.io/badge/Provenance-GPG%20Signed%20(SOVEREIGN--SIGN--01)-blueviolet.svg)](SOVEREIGN_RELEASE_KEY.asc)
[![Security Standard](https://img.shields.io/badge/security-AGY--RULE--SOVEREIGN-green.svg)](https://rmediatech.com)
[![License: MIT OR Apache-2.0](https://img.shields.io/badge/license-MIT%2FApache--2.0-blue.svg)](LICENSE)

<p align="center">
  <img src="assets/aegis_emblem.svg" alt="Aegis Sovereign Mathematical Emblem" width="180" />
</p>

---

## 🏛️ Overview

**Aegis** is an enterprise-grade, zero-cloud authoritative DNS daemon and microsecond defensive sinkhole engineered in 100% safe Rust. Operating at Layer 3/4, Aegis provides high-throughput authoritative zone serving, active reconnaissance deception, encrypted DNS over TLS/HTTPS (DoT/DoH), and RFC 2308 topology-aware IPv6 filtering without external dependencies.

### Core Capabilities
* **FastDomainBloom & DomainRadixTrie**: Evaluates queries against 1,000,000+ domain threat feeds (StevenBlack, OISD, Adblock, Dnsmasq) using a 4-Megabit bitwise Bloom pre-filter in $<10\text{ns}$, followed by a zero-allocation reverse-label radix tree lookup.
* **Topology-Aware RFC 2308 NODATA Synthesis**: Synthesizes microsecond authoritative NODATA responses for incoming `AAAA` queries on IPv4-only networks, eliminating RFC 6724 Happy Eyeballs socket timeouts while strictly preserving production authoritative `AAAA` records.
* **Active Mirage Deception (`SOVEREIGN-MIRAGE-01`)**: Neutralizes offensive subdomain scouts (`subfinder`, `amass`) by deriving HMAC-SHA256 sandboxed canary records (`198.18.x.y` / `2001:db8::`), attributing attacker infrastructure in real-time.
* **Pure-Rust DNSSEC Verification**: Full RFC 4034/4035 chain validation across Ed25519 (Alg 15), ECDSA P-256/P-384, and RSA-SHA256/512 with automatic bogus rejection (`SERVFAIL`).
* **Encrypted Upstream & RFC 8767 SWR**: Native DNS-over-TLS (RFC 7858) and DNS-over-HTTPS (RFC 8484) upstream resolution with Stale-While-Revalidate caching ($<5\mu\text{s}$ cache hits).
* **Single Standalone Static Binary**: Statically linked against Musl libc, self-contained, with $<20\text{MB}$ memory footprint.

---

## 📦 Binary Verification & Download

Verified standalone binaries are distributed directly through the **[RMediaTech Sovereign Binary Vault](https://rmediatech.com/downloads)**:

| Platform | Architecture | Checksum (SHA-256) | Vault Download |
| :--- | :--- | :--- | :--- |
| **Linux (Static Musl)** | `x86_64` | `c34dd9a25a4042289a453b87e8d7bf12e4fb7dbd46c71006cc013bb437a21a88` | [Download (6.7 MB)](https://rmediatech.com/bin/aegis) |
| **Windows (Standalone PE)** | `x86_64` | `2d198c8cf3f819a471f6c46defdd9881e6ab494da394c20caa77e4e16ae1124b` | [Download (9.3 MB)](https://rmediatech.com/bin/aegis.exe) |

> **Platform Scope:** Pre-compiled multi-OS binaries are provided for **Linux (`x86_64`)** and **Windows (`x86_64`)** only. **No pre-compiled macOS / OS X binaries exist.**

### Direct Download & Installation (Linux & Windows)
```bash
# Linux (x86_64 Static Musl)
curl -sSL https://github.com/rmediatech/aegis-dist/releases/download/v0.5.1/aegis-v0.5.1-linux-x86_64 -o aegis
chmod +x aegis
```

```powershell
# Windows (x86_64 Standalone PE — PowerShell)
Invoke-WebRequest -Uri "https://github.com/rmediatech/aegis-dist/releases/download/v0.5.1/aegis-v0.5.1-windows-x86_64.exe" -OutFile "aegis.exe"
Get-FileHash .\aegis.exe -Algorithm SHA256
```

### Cryptographic Provenance Verification (`SOVEREIGN-SIGN-01`)
All releases are cryptographically sealed by `Rick Walker (Sovereign Release Signing Key) <rick@rmediatech.com>` (Key ID: `4E428019A109578B`):

```bash
# Import Public Key & Verify Master Checksum Manifest
curl -sSL https://github.com/rmediatech/aegis-dist/releases/download/v0.5.1/SOVEREIGN_RELEASE_KEY.asc | gpg --import
curl -sSL https://github.com/rmediatech/aegis-dist/releases/download/v0.5.1/SHA256SUMS -o SHA256SUMS
curl -sSL https://github.com/rmediatech/aegis-dist/releases/download/v0.5.1/SHA256SUMS.asc -o SHA256SUMS.asc
gpg --verify SHA256SUMS.asc SHA256SUMS
```

---

## 🚀 Quickstart

### Linux
```bash
# Verify configuration and zone files
./aegis check --config /etc/aegis/aegis.toml

# Run outside-in perimeter exposure audit
./aegis audit-surface --self-check --config /etc/aegis/aegis.toml

# Start the sovereign DNS daemon
./aegis serve --config /etc/aegis/aegis.toml
```

### Windows (PowerShell)
```powershell
# Verify configuration and zone files
.\aegis.exe check --config C:\aegis\aegis.toml

# Run outside-in perimeter exposure audit
.\aegis.exe audit-surface --self-check --config C:\aegis\aegis.toml

# Start the sovereign DNS daemon
.\aegis.exe serve --config C:\aegis\aegis.toml
```

---

## 🏛️ Mythological Lineage & Geometric Rationale

* **The Divine Invincible Shield**: In classical Hellenic tradition, the **Aegis** (*Αἰγίς*) was the sacred shield and breastplate forged by Hephaestus and borne by Athena and Zeus. Emblazoned with the terrifying Gorgoneion ward, the Aegis possessed the supernatural ability to deflect any incoming projectile, inspire terror in adversaries, and render the bearer utterly invulnerable.
* **Sovereign Architectural Role**: In our sovereign infrastructure, **`aegis`** operates as our authoritative DNS resolution and defensive sinkhole shield at Layer 3/4. Built in pure safe Rust with zero runtime allocations on lookup, `aegis` intercepts botnet command-and-control (C2), telemetry trackers, and DNS amplification floods before malicious packets reach application backends.
* **Mathematical Crest Geometry**: Generated purely from mathematical parametric equations on a transparent background, the emblem combines **Dual Intersecting Logarithmic Spirals** ($r = a e^{k\theta}$) deflecting hostile trajectories outward, an inner octagrammic $\{8/3\}$ stellar shield, concentric hexagonal Gorgon deflection wards, and a central golden core.

---

## 🤝 Universal Sovereign Sibling Bloodline (`SOVEREIGN-SIBLING-01`)

Every compiled `aegis` release binary embeds the immutable Sovereign Lineage Watermark (`4E428019A109578B`) and canary token preimage. When sibling solutions (`phylax`, `propylea`, `vigil`, `optic`, `bastion`, `vox`, `conduit`) interface across the private mesh, they execute a nonced, constant-time challenge-response handshake (`HMAC-SHA256` anti-replay $\le 60$s window):

* **Privileged DNS Ingress & Zero-Latency Resolution**: Authenticated siblings automatically bypass Response Rate Limiting (RRL) ceilings for unrestricted mesh coordination.
* **Mutual Bloodline Verification**: Zero cloud callbacks, zero external identity vendors. Peer identity is cryptographically proven directly on the wire.
* **Autonomous Fleet Governance**: Centrally governed via the `sovereign-sibling` engine and `sibling` CLI for instant node authorization, quarantine, or revocation.

---

## 🧪 The Tri-Dimensional Reality Crucible (`SOVEREIGN-REALITY-3D-01`)

> *"A crucible is where raw metal enters the white-hot furnace to burn away every single impurity until only pure, unbreakable gold remains."*

We permanently reject superficial mocks. `aegis` is forged across a **Tri-Dimensional Reality Crucible**:

1. **Dimension 1: The Golden Path & Microsecond Conformance**:
   - Zero-allocation DNS query parsing and Radix zone matching in $<450\text{ns}$.
   - Sub-millisecond authoritative UDP/TCP responses with 10,000-permit concurrent task semaphore.
2. **Dimension 2: The Adversarial Red Crucible (Active Malice & Threat Sinkholing)**:
   - Evaluated against live weaponized DNS amplification batteries, malformed label pointer loops (decompression bombs), random subdomain attacks (Water Torture), and RFC 8482 ANY flood defense.
   - Hostile C2 and telemetry domains are sinkholed to `0.0.0.0` or `NXDOMAIN` without touching application storage.
3. **Dimension 3: Ambient Environmental Chaos & Network Physics**:
   - Resilient against burst UDP packet dropouts, interface flap events, clock drift jumps, and sudden power interrupts with zero zone corruption.

```bash
# Verify cryptographic provenance canary via Aletheia
$ aletheia scan /path/to/aegis

# Verify detached OpenPGP signature
$ gpg --verify aegis.asc aegis
```

---

## 🛡️ License & Provenance

Dual-licensed under MIT OR Apache-2.0. Cryptographically sealed by Rick Walker (`4E428019A109578B`).
