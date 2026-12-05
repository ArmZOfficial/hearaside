<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="web/site/public/logo-white.svg">
  <source media="(prefers-color-scheme: light)" srcset="web/site/public/logo-dark.svg">
  <img alt="HEARASIDE" src="web/site/public/logo-dark.svg" width="84">
</picture>

# HEARASIDE

**Free, open-source VST3/VST2 audio routing & remote singing suite for music streamers.**  
Separate **"What you hear"** in your headphones from **"What viewers hear"** in OBS, Streamlabs, or TikTok LIVE Studio — directly from your DAW, with zero virtual audio cables.

**English** · [ภาษาไทย](README.th.md) · [Website](https://hearaside.netlify.app) · [Releases](https://github.com/ArmZOfficial/hearaside/releases) · [Rust Migration](docs/PLAN-rust-migration.md)

[![License: MIT](https://img.shields.io/github/license/ArmZOfficial/hearaside?style=flat-square)](LICENSE)
[![Latest Release](https://img.shields.io/github/v/release/ArmZOfficial/hearaside?style=flat-square)](https://github.com/ArmZOfficial/hearaside/releases)
[![Rust CI](https://img.shields.io/github/actions/workflow/status/ArmZOfficial/hearaside/rust.yml?branch=main&style=flat-square&label=Rust%20CI)](https://github.com/ArmZOfficial/hearaside/actions/workflows/rust.yml)
[![Golden DSP Tests](https://img.shields.io/github/actions/workflow/status/ArmZOfficial/hearaside/compat-golden.yml?branch=main&style=flat-square&label=Golden%20Tests)](https://github.com/ArmZOfficial/hearaside/actions/workflows/compat-golden.yml)
[![ABI Layout](https://img.shields.io/github/actions/workflow/status/ArmZOfficial/hearaside/compat-layout.yml?branch=main&style=flat-square&label=SHM%20v14%20Layout)](https://github.com/ArmZOfficial/hearaside/actions/workflows/compat-layout.yml)

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="web/site/public/screens/hub-en-dark.webp">
  <source media="(prefers-color-scheme: light)" srcset="web/site/public/screens/hub-en-light.webp">
  <img alt="HEARASIDE Hub interface" src="web/site/public/screens/hub-en-dark.webp" width="820">
</picture>

</div>

---

## Why HEARASIDE?

Music streamers who process vocals or instruments in a DAW face two recurring problems:

1. **Split monitoring vs. stream mix:** You want viewers to hear your fully processed vocal chain (EQ, compression, reverb, mastering), while keeping your own headphone monitor clean or adjusted independently — without fragile virtual audio cables, clock drift, or extra latency.
2. **Affordable remote collaboration:** Lossless DAW audio sharing and remote singing sessions are often locked behind paid subscriptions or expensive studio hardware.

HEARASIDE solves both in a single, free, MIT-licensed suite: **DAW plugins**, a **native OBS Studio source**, an **8-person low-latency WebRTC/Opus Friends Room** with Jamulus-style mix-minus, and **HAS Karaoke**, a standalone ASIO-direct companion app.

---

## Architecture

```mermaid
flowchart LR
  subgraph DAW["DAW (Studio One · Cubase · Reaper · FL · Ableton)"]
    T1["Audio / Vocal Tracks<br/>+ HEARASIDE Track"]
    APP["Program Audio<br/>(HEARASIDE App Audio)"]
    M["Master Bus<br/>(EQ / Comp / Mastering)<br/>→ HEARASIDE Hub"]
    T1 --> M
    APP --> M
  end

  M -- "Headphone Mix<br/>(zero extra delay)" --> HP["Your Headphones"]
  M -- "Lock-Free Shared Memory<br/>(Protocol v14)" --> OBS["OBS / Streamlabs<br/>(HEARASIDE Source)"]
  M -- "Virtual Mic" --> TT["TikTok LIVE Studio"]
  M <-- "WebRTC / Opus 5 ms<br/>(Mix-Minus + Line Up)" --> FR["Friends Room (up to 8)<br/>Browser / HAS Karaoke"]
```

---

## Components

| Component | Where it runs | Purpose |
|---|---|---|
| **HEARASIDE Track** | Last insert on each DAW track (VST3 / VST2) | Independent **You hear / Viewers hear** switches, per-track headphone & viewer levels, per-track viewer sync delay (0–500 ms), pan, solo, stems, and DAW-routed Friend Input mode. |
| **HEARASIDE Hub** | Single insert on Master bus (VST3 / VST2) | Captures mastered stream mix for OBS/Virtual Mic, builds your headphone mix from all tracks, remote-controls every track, ITU-R BS.1770 LUFS meter, lookahead brick-wall limiter, panic mute, listen-as-viewers, auto vocal sync, Friends Room host, and local REST API. |
| **HEARASIDE OBS Source** | Native OBS Studio 32+ plugin | Reads Stream Mix (or Stems 1–8) from shared memory with adaptive low-latency buffering (~11 ms at 256-sample DAW buffer), PI clock-drift compensation, sample-rate conversion, and Stream Deck–ready hotkeys. |
| **HEARASIDE App Audio** | Any DAW track or Input channel (Windows) | Captures audio from a specific app (YouTube, Spotify, browser) or all system audio excluding the DAW directly into a track, with built-in WAV Print recording. |
| **HAS Karaoke** | Standalone Windows desktop app | Low-latency companion client for remote singing with **HAS Direct** (native COM-based ASIO driver host, no Steinberg SDK required), 5 ms Opus packets, automatic 48 kHz switching, and LAN / Radmin VPN direct links. |
| **Website & Optional Account** | [hearaside.netlify.app](https://hearaside.netlify.app) (`web/site`) | Downloads, documentation, optional browser device sign-in for permanent share/friend links, and cross-device appearance sync. Audio never routes through the web server. |

<details>
<summary><strong>More screenshots (Track &amp; Share / Friends Room)</strong></summary>
<br>
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="web/site/public/screens/track-en-dark.webp">
    <source media="(prefers-color-scheme: light)" srcset="web/site/public/screens/track-en-light.webp">
    <img alt="HEARASIDE Track" src="web/site/public/screens/track-en-dark.webp" width="46%">
  </picture>
  &nbsp;
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="web/site/public/screens/share-en-dark.webp">
    <source media="(prefers-color-scheme: light)" srcset="web/site/public/screens/share-en-light.webp">
    <img alt="HEARASIDE Share and Friends Room" src="web/site/public/screens/share-en-dark.webp" width="46%">
  </picture>
</p>
</details>

---

## Quick Start (Users)

1. Download the latest installer (`HEARASIDE-Setup-1.0.10.exe`, and `HAS-Karaoke-1.0.10.exe` for friends) from [GitHub Releases](https://github.com/ArmZOfficial/hearaside/releases) or [hearaside.netlify.app/download](https://hearaside.netlify.app/download).
2. Close your DAW, OBS Studio, and Streamlabs Desktop, then run the single-file installer (includes Hub, Track, App Audio, OBS Source, and bundled `cloudflared` for HTTPS sharing).
3. In your DAW: rescan plugins, place **HEARASIDE Hub** on the **Master** bus, and place **HEARASIDE Track** as the last insert on each track you want to hear.
4. In OBS Studio: add a **HEARASIDE** audio source and set Audio Monitoring to **Monitor Off** (disable Desktop Audio if your DAW outputs to it).

> [!IMPORTANT]
> **Update all components together** across every DAW, OBS, and friend machine. Versions that change the shared-memory protocol (currently `v14`) are not compatible with older binaries.

---

## Key Features

- **Mastering split on Master bus:** Plugins placed *above* HEARASIDE Hub shape the viewer stream mix (and DAW offline exports); plugins *below* Hub affect only your headphones.
- **Auto Vocal Sync:** Hold headphones near your mic for 3 seconds — Hub measures the direct vs. mic path delta and automatically dials in sync delay so vocals align tightly with backing tracks for viewers.
- **8-Person Friends Room (Jamulus-style Mix-Minus):**
  - Each friend gets a private browser or HAS Karaoke link (`/s/<token>`) with 5 ms Opus packets over WebRTC (UDP 47830–47999), LAN, Radmin VPN, or automatic `cloudflared` HTTPS tunnel.
  - Friends hear the backing track, you, and every other friend *except themselves* immediately.
  - **Line up for viewers:** Hub continuously measures each friend's round-trip delay and aligns the viewer stream mix so everyone lands on beat for the audience without adding monitoring delay for performers.
  - **Mix friends inside your DAW:** Route any remote friend through your own EQ, Compressor, Auto-Tune, and Reverb using a paired top/bottom **HEARASIDE Track** with built-in anti-double-monitoring safety.
- **Local REST API & OBS Hotkeys:** Control mute, viewer-preview, track levels, and routing via `http://127.0.0.1:47800/api/v1` ([`docs/rest-api.md`](docs/rest-api.md)) or bind OBS hotkeys (`Settings → Hotkeys → HEARASIDE`) to Stream Deck.
- **Bilingual & Accessible UI:** Native high-contrast **Frosted Studio** UI with Light/Dark/System themes, 100–200% scaling, reduced-motion mode, and full English & Thai localization.

---

## C++/JUCE → Rust Migration

HEARASIDE is actively migrating its ~43,000-line C++/JUCE codebase to **pure MIT-licensed Rust** using a strangler-pattern plan ([`docs/PLAN-rust-migration.md`](docs/PLAN-rust-migration.md), active branch [`rs/R3.3-share-server`](https://github.com/ArmZOfficial/hearaside/tree/rs/R3.3-share-server)) to guarantee memory/thread safety across real-time audio & networking, remove AGPLv3 JUCE constraints, and enable clean cross-platform Windows and macOS builds.

| Phase | Scope | Status |
|---|---|---|
| **R0 / G0** | v1.0.10 ABI/state/parameter compatibility fixtures, 58 bit-exact golden DSP/net captures, framework & UI spikes | ✅ Fixtures & decisions complete |
| **R1** | Cargo workspace (`rust/`) & cross-language lock-free `hs-bus` (SHM v14, C++ ↔ Rust verified) | 🟨 Windows done; POSIX CI remaining |
| **R2 / G1** | `hs-dsp`, `hs-engine`, zero-alloc RT safety (`rt_safety`), C ABI bridge (`hs-ffi`) — Rust CPU ≈ C++ (−0.6%) | ✅ Complete (full Rust migration chosen) |
| **R3** | `hs-net` (HRA1/2/3 wire, Opus, WebRTC, `ShareServer`, REST API), `hs-app`, `hs-testkit` | ✅ Complete (110+ C++ bugs fixed in port) |
| **R4** | `hs-obs` native OBS Source (`cdylib`) + `hs-streamlabs-setup` | 🟨 Core & FFI complete; host update test pending |
| **R5** | `hs-ui` (Slint renderer, design tokens, contrast ≥ 5.2:1) + `hs-win::asio` + `HAS Karaoke` | 🟨 `hs-ui` & ASIO complete; app assembly in progress |
| **R6–R9** | Rust DAW plugins (`Track`, `App Audio`, `Hub`), 5-DAW host matrix, unified installer, C++ removal | ⬜ Planned |

---

## Building & Testing from Source

### C++ / JUCE Build (Windows)

Requires **Visual Studio 2022 Build Tools (C++)**, **CMake ≥ 3.25**, **Ninja**, and **Git**.

```powershell
# 1. Fetch pinned dependencies (JUCE 8.0.15, libobs 32.2.2 headers, speexdsp)
.\scripts\fetch-deps.ps1

# 2. Build and run the full test suite (requires OBS Studio installed for OBS plugin target)
.\build.ps1 -Test

# 3. Optional: include VST2 (requires your own licensed Steinberg VST2 SDK; never commit it)
.\build.ps1 -Vst2Sdk C:\path\to\vstsdk2.4 -Test

# 4. Build the Windows Inno Setup installer
.\build.ps1 -Vst2Sdk C:\path\to\vstsdk2.4 -Installer
```

### Rust Workspace (`rust/`)

Requires Rust toolchain pinned by [`rust/rust-toolchain.toml`](rust/rust-toolchain.toml).

```powershell
cd rust
cargo test --workspace --locked
cargo clippy --workspace --all-targets --locked -- -D warnings
cargo fmt --all -- --check
cargo deny --locked check licenses bans sources
```

See [`rust/README.md`](rust/README.md) for compatibility fixture checks (`hs-compat-dump`) and WebRTC/Chrome integration tests.

### Web Companion (`web/site`)

```powershell
cd web/site
npm ci
npm test
npm run dev   # runs locally with STORE=memory (no Supabase required)
```

---

## License & Dependencies

All original HEARASIDE source code (`libs/*`, `plugins`, `apps`, `obs`, `rust`, `tools`, `web`) is licensed under the **[MIT License](LICENSE)**, Copyright © 2026 ArmZ.  
Distributed binaries also comply with the licenses of bundled third-party components:

| Component | License |
|---|---|
| HEARASIDE source code | MIT |
| JUCE 8 (current C++ plugins; being replaced by Rust) | AGPLv3 or Commercial |
| VST3 SDK (3.8+) | MIT |
| OBS / `libobs` (OBS plugin) | GPLv2 |
| `speexdsp` | BSD-3-Clause |
| Anuphan font (`external/fonts`) | SIL OFL 1.1 |
| `cloudflared` (bundled in Windows installer) | Apache-2.0 |

---

## Contributing & Security

- Read **[CONTRIBUTING.md](CONTRIBUTING.md)** for branch guidelines, real-time audio-thread safety rules, and PR conventions.
- Read **[SECURITY.md](SECURITY.md)** to report security vulnerabilities responsibly.
- Participation in this project is governed by our **[Code of Conduct](CODE_OF_CONDUCT.md)**.
