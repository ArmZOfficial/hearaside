# HEARASIDE: Open-Source Ecosystem & Growth Plan (O0–O5)

> Companion plan to [`PLAN-rust-migration.md`](PLAN-rust-migration.md) (`R0–R9`), [`PLAN-v2-realtime-karaoke.md`](PLAN-v2-realtime-karaoke.md), and [`PLAN-karaoke-exe.md`](PLAN-karaoke-exe.md).  
> **Goal:** Turn HEARASIDE from a solo-built engineering codebase into a widely adopted, contributor-friendly open-source audio project and reusable Rust ecosystem dependency — running in parallel with our core technical phases (`R4–R9`).

---

## 0. Status Overview

Update this table whenever a task closes.

| Phase | Name | Runs Alongside | Size | Status |
|---|---|---|---|---|
| **O0** | Repo & Community Readiness (100% GitHub Health) | Anytime | S | 🟨 `O0.1` ✅ (English README, `README.th.md`, `CONTRIBUTING`, `SECURITY`, `CODE_OF_CONDUCT`, description & topics); `O0.2` ✅ (Issue & PR templates); `O0.3` ⬜ (Verify green CI on `main`); `O0.4` ⬜ (Enable Discussions & seed `good first issue` tickets) |
| **O1** | Public Launch & Real User Adoption | `R4`–`R5` | M | ⬜ `O1.1` OBS Resources listing · `O1.2` 60–90s demo video · `O1.3` Community launch posts · `O1.4` Real-user DAW feedback loop |
| **O2** | Standalone Rust Crate Extraction (`crates.io`) | `R5`–`R6` | M | ⬜ `O2.1` Decouple `hs-win::asio` (COM ASIO host, zero Steinberg SDK) · `O2.2` Publish `0.1.0` to `crates.io` · `O2.3` Evaluate publishing lock-free SHM broadcast ring (`hs-bus`) |
| **O3** | External Contributors & Upstream PRs | `R5`–`R8` | L | ⬜ `O3.1` Contributor onboarding via DAW matrix / localization / macOS tasks · `O3.2` Upstream bug fixes to `nice-plug`, `slint`, `libobs`, `rust-audio` crates |
| **O4** | Security, Supply Chain & OpenSSF Readiness | `R8`–`R9` | S | ⬜ `O4.1` OpenSSF Scorecard + `cargo-audit` / Dependabot · `O4.2` Checksums (`SHA256SUMS`) & signed releases · `O4.3` Pure MIT binary distribution (post-JUCE removal in `R9`) |
| **O5** | OSS Program & Grant Eligibility Checkpoints | Ongoing | S | ⬜ Track Stars, downloads, dependent repos, merged external/upstream PRs, and OpenSSF score |

---

## Phase O0: Repository & Community Readiness

**Objective:** Make the repository immediately understandable, trustworthy, and easy to contribute to for any international developer, musician, or OSS program reviewer.

- [x] **O0.1 — English-first root documentation & metadata**
  - Standardize `README.md` (English primary) + preserve full Thai guide at `README.th.md`
  - Standardize `CONTRIBUTING.md`, `SECURITY.md`, `CODE_OF_CONDUCT.md`, keep `LICENSE` (MIT)
  - Set GitHub repo Description and Topics (`open-source`, `vst3`, `obs-plugin`, `rust`, `cpp`, `audio`, `webrtc`, `dsp`)
- [x] **O0.2 — Issue & Pull Request templates (`.github/`)**
  - Bug Report template (`.github/ISSUE_TEMPLATE/bug_report.md`)
  - Feature Request template (`.github/ISSUE_TEMPLATE/feature_request.md`)
  - DAW / OBS Compatibility Report template (`.github/ISSUE_TEMPLATE/daw_compatibility.md`)
  - Pull Request template (`.github/PULL_REQUEST_TEMPLATE.md`) with real-time audio-thread safety checklist
- [ ] **O0.3 — Verify green CI on `main`**
  - Confirm `rust.yml`, `compat-golden.yml`, and `compat-layout.yml` pass cleanly on `main` so all README badges are green
- [ ] **O0.4 — Enable GitHub Discussions & seed starter issues**
  - Enable Discussions in repo Settings (Q&A, DAW Setup Help, Show & Tell)
  - Open 5–10 well-scoped issues tagged `good first issue` / `help wanted`:
    1. DAW host-matrix testing (Studio One 7, Cubase 15, Reaper, FL Studio, Ableton Live)
    2. Second audio interface test for `hs-win::asio` (non-SSL ASIO drivers)
    3. POSIX shared-memory CI verification on Linux/macOS (`R1`)
    4. Additional UI translations (`plugins/common` / `hs-app` strings)
    5. OBS GUI + Streamlabs Desktop end-to-end validation for `hs-obs` (`R4`)

---

## Phase O1: Public Launch & Real User Adoption

**Objective:** Move HEARASIDE from 0 external adoption to an active community of music streamers, VTubers, and audio developers generating real downloads, stars, issues, and feedback.

**Runs alongside:** `R4` (OBS Rust source) and `R5` (HAS Karaoke Rust).

- [ ] **O1.1 — Submit to OBS Project Resources (Plugins)**
  - Publish HEARASIDE at [obsproject.com/forum/resources](https://obsproject.com/forum/resources/) under **Audio / Plugins**
  - Point download URL directly to `https://github.com/ArmZOfficial/hearaside/releases/latest` so downloads are tracked publicly on GitHub
- [ ] **O1.2 — Record a 60–90 second demo video**
  - Visual flow:
    1. Show vocal track in DAW with EQ + Comp + Reverb (`You hear = OFF`, `Viewers hear = ON`)
    2. Show OBS receiving the mastered stream mix with ~11 ms latency and zero virtual audio cables
    3. Show 2–3 friends joining the Friends Room / HAS Karaoke with mix-minus & *Line up*
    4. End screen: "100% Free & MIT Open Source — `github.com/ArmZOfficial/hearaside`"
- [ ] **O1.3 — Launch across targeted communities**
  - **Creator / Streamer communities:** YouTube (`@ArmZOfficial`), X (`@armzchan00`), `r/obs`, `r/VTuberTech`, `r/audioengineering`, Thai streamer/music groups
  - **Developer communities (Rust migration angle):** `r/rust`, Hacker News (`Show HN`), Rust Audio Discord — highlight the ~43k LOC C++/JUCE → Rust strangler migration, zero-alloc RT safety, and COM-based ASIO without the Steinberg SDK
- [ ] **O1.4 — Feedback & triage loop**
  - Convert user questions and DAW quirks into documented issues and FAQ entries in `README.md` / `web/site`

### Ready-to-Use Launch Copy Templates

<details>
<summary><strong>OBS Forum / r/obs / r/VTuberTech Post Template</strong></summary>

**Title:** `HEARASIDE (Free, MIT Open Source) — Route DAW audio directly into OBS with separate headphone/viewer mixes & 8-person remote singing (no virtual cables)`

**Body:**
> I built **HEARASIDE** for music streamers, vocalists, and VTubers who process vocals/instruments in a DAW (Studio One, Cubase, Reaper, FL Studio, Ableton) and stream via OBS, Streamlabs, or TikTok LIVE Studio.
>
> **What it does:**
> - **Split "You hear" vs. "Viewers hear" per track:** Send fully mastered vocals (EQ/Comp/Reverb/Auto-Tune) to viewers while keeping your headphone monitor clean or adjusted independently — no Voicemeeter or virtual audio cables.
> - **Direct DAW → OBS Source plugin:** Lock-free shared memory with adaptive low-latency buffering (~11 ms at 256 samples), clock-drift compensation, LUFS metering, and a lookahead limiter.
> - **8-person remote Friends Room + HAS Karaoke:** Sing together online with Jamulus-style mix-minus, 5 ms Opus packets, automatic viewer timeline alignment (*Line up*), and optional DAW plugin processing on remote friends' vocals.
> - **100% free & MIT open source** (single-file Windows installer, macOS port in progress).
>
> - Website & Downloads: https://hearaside.netlify.app
> - Source & Releases: https://github.com/ArmZOfficial/hearaside
>
> Feedback and DAW compatibility reports are very welcome!

</details>

<details>
<summary><strong>r/rust / Show HN Post Template (Engineering Angle)</strong></summary>

**Title:** `Show HN: Migrating a 43k-LOC C++/JUCE real-time DAW + OBS audio suite to Rust (zero-alloc RT audio, lock-free SHM, COM ASIO without Steinberg SDK)`

**Body:**
> I'm migrating **HEARASIDE** — an MIT-licensed VST3 + OBS Studio audio routing and 8-person remote singing suite — from ~43,000 lines of C++/JUCE to pure Rust using a strangler-pattern plan.
>
> Highlights so far (Phases R0–R5.2):
> - **Cross-language lock-free shared-memory bus (`hs-bus`)** verified bit-exact between C++ and Rust (`v14` layout fixtures).
> - **Zero-allocation real-time audio engine (`hs-dsp`, `hs-engine`)** verified with a counting global allocator (`rt_safety`) and 58 bit-exact golden DSP/network captures; Rust CPU matches C++ (−0.6%).
> - **Hand-written COM ASIO host (`hs-win::asio`)** loading Windows ASIO drivers directly from `HKLM\SOFTWARE\ASIO` without the proprietary Steinberg ASIO SDK.
> - **110+ C++ audio/concurrency bugs uncovered and fixed** during the Rust port.
>
> Repo: https://github.com/ArmZOfficial/hearaside  
> Rust migration plan & progress: https://github.com/ArmZOfficial/hearaside/blob/rs/R3.3-share-server/docs/PLAN-rust-migration.md

</details>

---

## Phase O2: Standalone Rust Crate Extraction (`crates.io`)

**Objective:** Give back reusable building blocks to the Rust audio ecosystem so other projects can depend on HEARASIDE's core crates.

**Runs alongside:** `R5`–`R6` (after `hs-win::asio` is validated on a second ASIO interface).

- [ ] **O2.1 — Extract `hs-win::asio` into a standalone crate**
  - Clean public API with no HEARASIDE-specific assumptions
  - Zero Steinberg ASIO SDK dependency (pure Windows COM vtable bindings)
  - Documented `unsafe` invariants, allocation-free callback guarantees, and golden sample-conversion tests
- [ ] **O2.2 — Publish `0.1.0` to `crates.io`**
  - Verify `docs.rs` builds cleanly (Windows target doc config in `Cargo.toml`)
  - Include runnable examples (list ASIO devices, sine-wave / loopback test)
  - Announce in Rust Audio community (`rust.audio` / Discord / `r/rust`)
- [ ] **O2.3 — Evaluate extracting `hs-bus` (lock-free cross-process audio ring buffer)**
  - Assess whether generalizing the Windows security-descriptor + POSIX shared-memory SPSC/SPMC audio ring buffer benefits other DAW/OBS/IPC audio tools

---

## Phase O3: External Contributors & Upstream PRs

**Objective:** Build a real contributor community around HEARASIDE while actively contributing fixes upstream to dependencies we rely on.

**Runs alongside:** `R5`–`R8`.

- [ ] **O3.1 — External contributor onboarding**
  - Keep `CONTRIBUTING.md`, `docs/HANDOFF.md`, and `good first issue` labels fresh
  - Respond promptly to external issues/PRs and credit contributors in release notes
  - Target milestone: **20+ unique external contributors** with merged PRs
- [ ] **O3.2 — Upstream contributions**
  - Whenever HEARASIDE hits a bug or missing feature in upstream dependencies (`nice-plug` / `nih-plug`, `slint`, `obs-studio`, `speexdsp` bindings, `rust-audio` crates), open clean, tested upstream PRs instead of carrying private forks indefinitely
  - Track merged upstream PRs publicly on `@ArmZOfficial`

---

## Phase O4: Security, Supply Chain & OpenSSF Readiness

**Objective:** Meet industry open-source security & supply-chain best practices before `v2.0` (pure Rust release).

**Runs alongside:** `R8`–`R9`.

- [ ] **O4.1 — Automated security & dependency workflows**
  - Add `.github/dependabot.yml` (Cargo, npm, GitHub Actions)
  - Add `cargo-audit` / OpenSSF Scorecard GitHub Action workflow
  - Maintain `cargo deny check licenses bans sources` on every PR
- [ ] **O4.2 — Release provenance & integrity**
  - Publish `SHA256SUMS.txt` with every GitHub Release
  - Document reproducible build steps for Windows & macOS
- [ ] **O4.3 — Pure MIT release milestone (`R9`)**
  - Complete removal of AGPLv3 JUCE dependency so the entire plugin & app suite ships under clean permissive licensing (while respecting GPLv2 boundary for the standalone `hs-obs` plugin)

---

## Phase O5: OSS Program & Grant Eligibility Checkpoints

Track progress against major open-source support programs (e.g., **Claude for Open Source**, **GitHub Sponsors**, **Open Collective**, **NLnet / NGI**):

| Signal | Baseline (Dec 2026) | Milestone 1 (Post-O1) | Milestone 2 (Post-O2/O3) |
|---|---|---|---|
| GitHub Stars (`hearaside`) | 0 | 50+ | 300+ |
| GitHub Release Downloads | 4 | 500+ | 5,000+ |
| Published `crates.io` Crates | 0 | 1 (`asio` crate) | 2 (`asio` + `shm-ring`) |
| Dependent Repos / Packages | 0 | 5+ | 50+ |
| Unique External Contributors (12 mo) | 0 | 5+ | 20+ |
| Merged Upstream PRs (12 mo) | 0 | 15+ | 100+ |
| GitHub Community Health Score | 100% (after O0.2) | 100% | 100% + OpenSSF Scorecard |
