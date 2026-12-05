# Security Policy

## Supported Versions

Security fixes are applied to the latest release on `main` and the active Rust migration branch (`rs/*`).

| Version | Supported |
|---|---|
| `1.0.x` (latest release) | ✅ |
| Older releases | ❌ |

## Scope

HEARASIDE includes components that handle untrusted or cross-process input, including:

- **Embedded ShareServer & WebRTC (`plugins/common`, `rust/crates/hs-net`)** — HTTP/WebSocket/WebRTC endpoints exposed via LAN, VPN, or `cloudflared` tunnels
- **Local REST API (`127.0.0.1:47800–47809`)** — authenticated local control interface
- **Cross-process Shared Memory IPC (`libs/ssbus`, `rust/crates/hs-bus`)** — Windows security descriptors and POSIX shared memory
- **Account & Permanent Link Web Service (`web/site`, `web/share-vercel`)** — device sign-in tokens and link resolution

## Reporting a Vulnerability

Please **do not** report security vulnerabilities through public GitHub issues.

Instead, report them privately via:
- **GitHub Security Advisories** (preferred): open a private vulnerability report in this repository's **Security** tab.
- **Direct contact:** reach out to `@ArmZOfficial` with details of the issue, reproduction steps, and affected component/version.

We will acknowledge receipt as quickly as possible and coordinate a fix before public disclosure.
