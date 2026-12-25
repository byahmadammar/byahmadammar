<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/byahmadammar-header-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/byahmadammar-header-light.svg" />
    <img src="./assets/byahmadammar-header.svg" alt="Ahmed Ammar (@byahmadammar) — Systems and Security Developer building pure-Rust portable Windows tools" width="100%" />
  </picture>
</p>

Systems and security developer in Egypt building portable, zero-telemetry Windows desktop tools in pure Rust — applied cryptography, Win32/NTFS safety invariants, fail-closed and read-only MCP servers, and native Arabic/RTL interfaces.

<div dir="rtl" align="right">

مطوّر أنظمة وأمن برمجيات في مصر — أبني أدوات سطح مكتب محمولة لنظام **Windows** بلغة **Rust** دون تتبّع أو اعتماد على السحابة، مع تركيز على التشفير التطبيقي، سلامة ملفات **NTFS**، خوادم **MCP** (بروتوكول سياق النماذج) الآمنة، ودعم **Arabic / RTL** الأصلي.

</div>

---

### Tool Suite Overview

| Tool | Version | Purpose | Surfaces & MCP Boundary | Distribution |
| --- | :---: | --- | --- | --- |
| [**ClipAegis**](https://github.com/byahmadammar/clipaegis) | `v1.1.0` | `DPAPI + AES-256-GCM` clipboard vault, 65-rule Secret Firewall & offline WinRT OCR | GPU GUI (EN/AR) · `Alt+V` HUD · CLI · **0-Leak MCP** | [Scoop](https://github.com/byahmadammar/scoop-bucket) · [Release ZIP](https://github.com/byahmadammar/clipaegis/releases/latest) |
| [**BuildReap**](https://github.com/byahmadammar/buildreap) | `v1.1.0` | 74-rule developer artifact & local AI model bloat reclaimer with NTFS hardlink math | GPU GUI (EN/AR) · `ratatui` TUI · CLI · **Guarded MCP** | [Scoop](https://github.com/byahmadammar/scoop-bucket) · [Release ZIP](https://github.com/byahmadammar/buildreap/releases/latest) |
| [**AegisFiles**](https://github.com/byahmadammar/aegisfiles) | `v1.3.2` | Crash-hardened, zero-footprint portable Windows 11 file manager (`GPUI + D3D11`) | Dual-Pane GUI (EN/AR) · CLI · **Read-Only MCP** | [Scoop](https://github.com/byahmadammar/scoop-bucket) · [Release ZIP](https://github.com/byahmadammar/aegisfiles/releases/latest) |
| **XPS Command Center** | `v0.3.1` | Pure-Rust Dell XPS 15 7590 hardware, `GTX 1650 D3cold`, `4K OLED` & Dual-Boot suite | `60fps` GPU GUI (EN/AR) · `ratatui` TUI · `xpscc/1` CLI | Local workstation build |

---

### Install All Public Releases in 2 Lines (Scoop)

[![Scoop Bucket CI](https://github.com/byahmadammar/scoop-bucket/actions/workflows/validate-manifests.yml/badge.svg)](https://github.com/byahmadammar/scoop-bucket/actions/workflows/validate-manifests.yml) [![License: MIT](https://img.shields.io/badge/License-MIT-334155?style=flat-square&labelColor=0F1623)](https://github.com/byahmadammar/scoop-bucket/blob/main/LICENSE)

All three open-source releases distribute through [`byahmadammar/scoop-bucket`](https://github.com/byahmadammar/scoop-bucket) with pinned `SHA-256` archive verification, zero telemetry, and isolated `persist: "data"` state across upgrades:

```powershell
scoop bucket add byahmadammar https://github.com/byahmadammar/scoop-bucket
scoop install clipaegis buildreap aegisfiles
```

---

### Flagship Open-Source Releases

#### <picture><source media="(prefers-color-scheme: dark)" srcset="./assets/clipaegis-logo-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="./assets/clipaegis-logo-light.svg" /><img src="./assets/clipaegis-logo.svg" alt="ClipAegis" width="26" height="26" align="absmiddle" /></picture>&nbsp; [ClipAegis](https://github.com/byahmadammar/clipaegis) — `v1.1.0`

**Zero-cloud `DPAPI + AES-256-GCM` Windows clipboard vault, 65-rule Secret Firewall, and fail-closed 0-leak MCP server** (`Rust` · `egui` GPU · `WinRT OCR` · `CLI` · `MCP`)

[![CI](https://github.com/byahmadammar/clipaegis/actions/workflows/ci.yml/badge.svg)](https://github.com/byahmadammar/clipaegis/actions/workflows/ci.yml) [![Latest Release](https://img.shields.io/github/v/release/byahmadammar/clipaegis?label=ClipAegis&style=flat-square&labelColor=0F1623&color=0F766E)](https://github.com/byahmadammar/clipaegis/releases/latest) [![Downloads](https://img.shields.io/github/downloads/byahmadammar/clipaegis/total?label=Downloads&style=flat-square&labelColor=0F1623&color=334155)](https://github.com/byahmadammar/clipaegis/releases/latest) [![MCP: 0-Leak](https://img.shields.io/badge/MCP-Mandatory%20Redaction-334155?style=flat-square&labelColor=0F1623)](https://github.com/byahmadammar/clipaegis#mcp-server-setup) [![License: MIT](https://img.shields.io/badge/License-MIT-334155?style=flat-square&labelColor=0F1623)](https://github.com/byahmadammar/clipaegis/blob/main/LICENSE)

<p align="center">
  <img src="https://raw.githubusercontent.com/byahmadammar/clipaegis/main/docs/screenshots/clipaegis-demo.gif" alt="ClipAegis v1.1.0 live demo showing Secret Firewall interception, Smart Paste redaction, offline OCR, and Quick-Paste HUD" width="100%" />
</p>

- **65-Rule Secret Firewall & Live Interception:** Blocks API keys, cloud tokens, JWTs, PEM/OpenSSH private keys, DB/URL basic-auth credentials, BIP-39 mnemonics, payment cards, and OTPs in RAM (`0` disk writes + 30s sequence-guarded OS auto-clear), with 1-click `Paste Redacted` (`Ctrl+Shift+R`) and a configurable Password-Manager Exclusion Manager (`excluded_processes.json`).
- **Hardware-Bound Vault & `<10 ms` Panic Wipe:** 256-bit CSPRNG master key wrapped via Windows `CryptProtectData`, `CAEGIS01` header bound as `AES-256-GCM` AAD, atomic `MOVEFILE_WRITE_THROUGH` commits, and armed double-press `Ctrl+Alt+Backspace` wipe measured live at **`9.52 ms`** in release builds (`78/78` locked tests).
- **Offline WinRT OCR, `Alt+V` Quick-Paste HUD & 0-Leak MCP:** Local `Windows.Media.Ocr` screenshot extraction, keyboard-first `Alt+V` HUD with Pinned Clips strip, bilingual EN / العربية RTL UI with Arabic-Indic digit normalization, and `clipaegis mcp` (`2024-11-05`–`2025-11-25`) guaranteeing `0` raw secret bytes ever cross `stdio`.

**[Download Portable ZIP (`v1.1.0`)](https://github.com/byahmadammar/clipaegis/releases/latest)** · `scoop install byahmadammar/clipaegis` · `claude mcp add clipaegis -- clipaegis mcp`

---

#### <picture><source media="(prefers-color-scheme: dark)" srcset="./assets/buildreap-logo-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="./assets/buildreap-logo-light.svg" /><img src="./assets/buildreap-logo.svg" alt="BuildReap" width="26" height="26" align="absmiddle" /></picture>&nbsp; [BuildReap](https://github.com/byahmadammar/buildreap) — `v1.1.0`

**Safe developer artifact and local AI model bloat reclaimer for Windows** (`Rust` · `egui` GPU · `ratatui` TUI · `CLI` · `MCP`)

[![CI](https://github.com/byahmadammar/buildreap/actions/workflows/ci.yml/badge.svg)](https://github.com/byahmadammar/buildreap/actions/workflows/ci.yml) [![Latest Release](https://img.shields.io/github/v/release/byahmadammar/buildreap?label=BuildReap&style=flat-square&labelColor=0F1623&color=047857)](https://github.com/byahmadammar/buildreap/releases/latest) [![Downloads](https://img.shields.io/github/downloads/byahmadammar/buildreap/total?label=Downloads&style=flat-square&labelColor=0F1623&color=334155)](https://github.com/byahmadammar/buildreap/releases/latest) [![MCP Ready](https://img.shields.io/badge/MCP-Guarded%20Stdio-334155?style=flat-square&labelColor=0F1623)](https://github.com/byahmadammar/buildreap#mcp-server-setup) [![License: MIT](https://img.shields.io/badge/License-MIT-334155?style=flat-square&labelColor=0F1623)](https://github.com/byahmadammar/buildreap/blob/main/LICENSE)

<p align="center">
  <img src="https://raw.githubusercontent.com/byahmadammar/buildreap/main/docs/screenshots/buildreap-gui-dashboard.png" alt="BuildReap v1.1.0 native GPU desktop dashboard" width="100%" />
</p>

- **74 Verified Artifact & AI Cache Rules:** Requires both a sibling manifest (`Cargo.toml`, `package.json`, `pyproject.toml`) and an internal tool marker; covers Rust, JS/TS, Python, .NET, C++, Java, and local AI caches (HuggingFace, Ollama, LM Studio `.gguf`, PyTorch, `uv`, `pnpm`, `cargo`, `gradle`).
- **Biggest Wins, `--html` Reports & NTFS Safety:** Ranks top physical space-reclaiming targets, exports standalone path-redacted HTML reports (`--html --redact-paths`), deduplicates NTFS hardlinks (`GetCompressedFileSizeW`), enforces `SHA-256` dry-run plans with TOCTOU locks, and guards active/dirty Git repos and NTFS junctions (`56/56` locked tests).
- **4-in-1 Single Portable Binary (EN/AR):** Native GPU GUI with live English / العربية RTL toggle, `ratatui` TUI, `clap` CLI, and `buildreap mcp` (`0` telemetry).

**[Download Portable ZIP (`v1.1.0`)](https://github.com/byahmadammar/buildreap/releases/latest)** · `scoop install byahmadammar/buildreap` · `claude mcp add buildreap -- buildreap mcp`

---

#### <picture><source media="(prefers-color-scheme: dark)" srcset="./assets/aegisfiles-logo-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="./assets/aegisfiles-logo-light.svg" /><img src="./assets/aegisfiles-logo.svg" alt="AegisFiles" width="26" height="26" align="absmiddle" /></picture>&nbsp; [AegisFiles](https://github.com/byahmadammar/aegisfiles) — `v1.3.2`

**Crash-hardened, zero-footprint portable file manager for Windows 11** (`Rust` · `GPUI` · `Direct3D 11` · `Read-Only MCP`)

[![CI](https://github.com/byahmadammar/aegisfiles/actions/workflows/ci.yml/badge.svg)](https://github.com/byahmadammar/aegisfiles/actions/workflows/ci.yml) [![Latest Release](https://img.shields.io/github/v/release/byahmadammar/aegisfiles?label=AegisFiles&style=flat-square&labelColor=0F1623&color=0369A1)](https://github.com/byahmadammar/aegisfiles/releases/latest) [![Downloads](https://img.shields.io/github/downloads/byahmadammar/aegisfiles/total?label=Downloads&style=flat-square&labelColor=0F1623&color=334155)](https://github.com/byahmadammar/aegisfiles/releases/latest) [![MCP: Read-Only](https://img.shields.io/badge/MCP-Strictly%20Read--Only-334155?style=flat-square&labelColor=0F1623)](https://github.com/byahmadammar/aegisfiles#read-only-mcp-server---ce-mcp) [![License: MIT](https://img.shields.io/badge/License-MIT-334155?style=flat-square&labelColor=0F1623)](https://github.com/byahmadammar/aegisfiles/blob/main/LICENSE)

<p align="center">
  <img src="https://raw.githubusercontent.com/byahmadammar/aegisfiles/main/docs/screenshots/06_live_v132_workspace_dark_en.png" alt="AegisFiles v1.3.2 dark workspace" width="100%" />
</p>

- **Built on [`gelenmedya/rustyfiles`](https://github.com/gelenmedya/rustyfiles) (MIT):** Pairs Özer Güzel's Direct3D 11 + GPUI engine with 11 surgical `v1.3.2`–`v1.3.4` security, crash, and RTL ports (PDF shell COM avoidance, checked archive timestamps, oversize Recycle Bin pre-partitioning, and Arabic F2 BiDi isolate stripping).
- **Speed, Crash Recovery & Strict Portable Isolation:** `~1 ms` local `Everything` IPC (`0` Everything files bundled) + automatic Native fallback + Smart Arabic search, handle-bound Recycle-Bin-only Copy Undo, transactional `.rnj`/`.jrn`/`.rfaside.rec` recovery, `6/6` PE `/DELAYLOAD` for Windows N/KN, `1,472` locked safe unit tests, and **`0` Registry / `0` `%APPDATA%` writes**.
- **Built-In Integrity & Read-Only MCP:** Streaming `.sha256` verifier (`--ce-verify-sha256`), literal zero-write `--ce-doctor`, and strictly read-only `aegisfiles --ce-mcp`.

**[Download Portable ZIP (`v1.3.2`)](https://github.com/byahmadammar/aegisfiles/releases/latest)** · `scoop install byahmadammar/aegisfiles` · `claude mcp add aegisfiles -- aegisfiles --ce-mcp`

---

### Upstream & Community Contributions

- **[`gelenmedya/rustyfiles`](https://github.com/gelenmedya/rustyfiles)** — Upstream reliability and data-safety contributions (unreadable `tags.json` overwrite protection, FLAC tail-block encoding validation, Windows N/KN `directlook.exe` Media Foundation `/DELAYLOAD`).
- **[`byahmadammar/scoop-bucket`](https://github.com/byahmadammar/scoop-bucket)** — Automated CI-verified Scoop bucket distributing `clipaegis`, `buildreap`, and `aegisfiles` with pinned `SHA-256` manifests.
- **[`byahmadammar/rustyfiles-ce`](https://github.com/byahmadammar/rustyfiles-ce)** — Upstream integration and PR staging fork *(for the standalone Portable release, see **[AegisFiles](https://github.com/byahmadammar/aegisfiles)**)*.

**Focus Areas:** `Rust` · `Win32 & NTFS Internals` · `Applied Cryptography & Privacy` · `AI Agent & MCP Tooling` · `Data Integrity & Crash Recovery` · `Arabic / BiDi Systems`
