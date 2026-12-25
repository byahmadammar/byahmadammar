### Ahmed Ammar (`@byahmadammar`)

Systems and security developer in Egypt building portable, zero-telemetry Windows desktop tools in Rust — applied cryptography, Win32/NTFS safety, read-only & redacted MCP servers, and Arabic/RTL interfaces.

<div dir="rtl" align="right">

مطوّر أنظمة وأمن برمجيات في مصر — أبني أدوات سطح مكتب محمولة لنظام **Windows** بلغة **Rust** دون تتبّع أو اعتماد على السحابة، مع تركيز على التشفير التطبيقي، سلامة ملفات **NTFS**، خوادم **MCP** الآمنة، وتجربة **Arabic / RTL** أصلية.

</div>

---

### Install All Flagship Tools in 2 Lines (Scoop)

[![Scoop Bucket CI](https://github.com/byahmadammar/scoop-bucket/actions/workflows/validate-manifests.yml/badge.svg)](https://github.com/byahmadammar/scoop-bucket/actions/workflows/validate-manifests.yml) [![License: MIT](https://img.shields.io/badge/License-MIT-f59e0b?style=flat-square)](https://github.com/byahmadammar/scoop-bucket)

All three open-source releases ship from [`byahmadammar/scoop-bucket`](https://github.com/byahmadammar/scoop-bucket) with pinned `SHA-256` verification, zero telemetry, and isolated `persist: "data"` storage:

```powershell
scoop bucket add byahmadammar https://github.com/byahmadammar/scoop-bucket
scoop install clipaegis buildreap aegisfiles
```

---

### Flagship Projects

<table>
<tr>
<td colspan="2" valign="top">

#### [ClipAegis](https://github.com/byahmadammar/clipaegis) — `v1.1.0`
**Zero-Cloud `DPAPI + AES-256-GCM` Windows Clipboard Vault, 65-Rule Secret Firewall & 0-Leak MCP Server** (`Rust` · `egui` GPU · `WinRT OCR` · `CLI` · `MCP`)

[![CI](https://github.com/byahmadammar/clipaegis/actions/workflows/ci.yml/badge.svg)](https://github.com/byahmadammar/clipaegis/actions/workflows/ci.yml) [![Latest Release](https://img.shields.io/github/v/release/byahmadammar/clipaegis?label=ClipAegis&style=flat-square&color=06B6D4)](https://github.com/byahmadammar/clipaegis/releases/latest) [![Downloads](https://img.shields.io/github/downloads/byahmadammar/clipaegis/total?label=Downloads&style=flat-square&color=0969da)](https://github.com/byahmadammar/clipaegis/releases/latest) [![MCP: 0-Leak](https://img.shields.io/badge/MCP-Mandatory%20Redaction-6366F1?style=flat-square)](https://github.com/byahmadammar/clipaegis#mcp-server-setup-1-line) [![License: MIT](https://img.shields.io/badge/License-MIT-f59e0b?style=flat-square)](https://github.com/byahmadammar/clipaegis/blob/main/LICENSE)

<p align="center">
  <img src="https://raw.githubusercontent.com/byahmadammar/clipaegis/main/docs/screenshots/clipaegis-demo.gif" alt="ClipAegis v1.1.0 Live Demo — Secret Firewall, Smart Paste Redaction, Offline OCR & Quick-Paste HUD" width="820" />
</p>

- **65-Rule Secret Firewall & Live Interception:** Blocks API keys, cloud tokens, JWTs, PEM/OpenSSH keys, DB/URL basic-auth credentials, BIP-39 mnemonics, payment cards, and OTPs in RAM (`0` disk writes + 30s sequence-guarded OS auto-clear), shows a live *"Secret Blocked!"* banner with 1-click `Paste Redacted` (`Ctrl+Shift+R`), and adds a **Password-Manager Exclusion Manager** (`excluded_processes.json`).
- **Hardware-Bound Vault & `<10 ms` Panic Wipe:** 256-bit CSPRNG master key wrapped via Windows `CryptProtectData`, `CAEGIS01` header bound as `AES-256-GCM` AAD, atomic `MOVEFILE_WRITE_THROUGH` commits, and armed double-press `Ctrl+Alt+Backspace` wipe verified live at **`9.52 ms`** in release builds (`78/78` locked tests).
- **Offline WinRT OCR, `Alt+V` Quick-Paste HUD & 0-Leak MCP:** Local `Windows.Media.Ocr` screenshot capture, keyboard-first `Alt+V` HUD with Pinned Clips strip, bilingual EN / العربية RTL UI with Arabic-Indic digit normalization, and `clipaegis mcp` (`2024-11-05`–`2025-11-25`) guaranteeing `0` raw secret bytes ever cross `stdio`.
- **[Download Portable ZIP (`v1.1.0`)](https://github.com/byahmadammar/clipaegis/releases/latest)** · `scoop install byahmadammar/clipaegis` · `claude mcp add clipaegis -- clipaegis mcp`

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### [BuildReap](https://github.com/byahmadammar/buildreap) — `v1.1.0`
**Safe Developer & AI Model Bloat Reclaimer for Windows** (`Rust` · `egui` GPU · `ratatui` TUI · `CLI` · `MCP`)

[![CI](https://github.com/byahmadammar/buildreap/actions/workflows/ci.yml/badge.svg)](https://github.com/byahmadammar/buildreap/actions/workflows/ci.yml) [![Latest Release](https://img.shields.io/github/v/release/byahmadammar/buildreap?label=BuildReap&style=flat-square&color=10B981)](https://github.com/byahmadammar/buildreap/releases/latest) [![Downloads](https://img.shields.io/github/downloads/byahmadammar/buildreap/total?label=Downloads&style=flat-square&color=0969da)](https://github.com/byahmadammar/buildreap/releases/latest) [![MCP Ready](https://img.shields.io/badge/MCP-Claude%20%7C%20Cursor%20%7C%20Stdio-6366F1?style=flat-square)](https://github.com/byahmadammar/buildreap#mcp-server-setup-1-line)

<p align="center">
  <img src="https://raw.githubusercontent.com/byahmadammar/buildreap/main/docs/screenshots/buildreap-gui-dashboard.png" alt="BuildReap v1.1.0 GPU Dashboard" width="100%" />
</p>

- **74 Verified Artifact & AI Cache Rules:** Requires both a sibling manifest and an internal tool marker; detects Rust, JS/TS, Python, .NET, C++, Java, and local AI caches (HuggingFace, Ollama, LM Studio `.gguf`, PyTorch, `uv`, `pnpm`, `cargo`, `gradle`).
- **Biggest Wins, `--html` Reports & NTFS Safety:** Highlights top space-reclaiming targets, exports standalone redacted HTML reports (`--html --redact-paths`), deduplicates NTFS hardlinks (`GetCompressedFileSizeW`), enforces SHA-256 dry-run plans with TOCTOU locks, and guards active/dirty Git repos and junctions (`56/56` locked tests).
- **4-in-1 Single Binary (EN/AR):** Native GPU GUI, `ratatui` TUI, CLI, and `buildreap mcp` (`0` telemetry).
- **[Download Portable ZIP (`v1.1.0`)](https://github.com/byahmadammar/buildreap/releases/latest)**  
  `scoop install byahmadammar/buildreap`  
  `claude mcp add buildreap -- buildreap mcp`

</td>
<td width="50%" valign="top">

#### [AegisFiles](https://github.com/byahmadammar/aegisfiles) — `v1.3.2`
**Crash-Hardened, Zero-Footprint Portable File Manager for Windows 11** (`Rust` · `GPUI` · `Direct3D 11` · `Read-Only MCP`)

[![CI](https://github.com/byahmadammar/aegisfiles/actions/workflows/ci.yml/badge.svg)](https://github.com/byahmadammar/aegisfiles/actions/workflows/ci.yml) [![Latest Release](https://img.shields.io/github/v/release/byahmadammar/aegisfiles?label=AegisFiles&style=flat-square&color=2ea043)](https://github.com/byahmadammar/aegisfiles/releases/latest) [![Downloads](https://img.shields.io/github/downloads/byahmadammar/aegisfiles/total?label=Downloads&style=flat-square&color=0969da)](https://github.com/byahmadammar/aegisfiles/releases/latest) [![MCP: Read-Only](https://img.shields.io/badge/MCP-Strictly%20Read--Only-10b981?style=flat-square)](https://github.com/byahmadammar/aegisfiles#read-only-mcp-server---ce-mcp)

<p align="center">
  <img src="https://raw.githubusercontent.com/byahmadammar/aegisfiles/main/docs/screenshots/06_live_v132_workspace_dark_en.png" alt="AegisFiles v1.3.2 Dark Workspace" width="100%" />
</p>

- **Built on [`gelenmedya/rustyfiles`](https://github.com/gelenmedya/rustyfiles) (MIT):** Pairs Özer Güzel's Direct3D 11 + GPUI engine with 11 surgical `v1.3.2`–`v1.3.4` security, crash, and RTL fixes (PDF shell COM avoidance, checked archive timestamps, oversize Recycle Bin pre-partitioning, Arabic F2 BiDi isolate stripping).
- **Speed, Recovery & Strict Portable Isolation:** `~1 ms` local `Everything` IPC (`0` Everything files bundled) + Native fallback + Smart Arabic search, handle-bound Recycle-Bin-only Copy Undo, transactional `.rnj`/`.jrn`/`.rfaside.rec` recovery, `6/6` PE `/DELAYLOAD` for Windows N/KN, `1,472` locked safe unit tests, and **`0` Registry / `0` `%APPDATA%` writes**.
- **Built-In Integrity & Read-Only MCP:** Streaming `.sha256` verifier (`--ce-verify-sha256`), literal zero-write `--ce-doctor`, and strictly read-only `aegisfiles --ce-mcp`.
- **[Download Portable ZIP (`v1.3.2`)](https://github.com/byahmadammar/aegisfiles/releases/latest)**  
  `scoop install byahmadammar/aegisfiles`  
  `claude mcp add aegisfiles -- aegisfiles --ce-mcp`

</td>
</tr>
</table>

---

### Upstream & Community Contributions

- **[`gelenmedya/rustyfiles`](https://github.com/gelenmedya/rustyfiles)** — Upstream reliability and data-safety contributions (unreadable `tags.json` overwrite protection, FLAC tail-block encoding validation, Windows N/KN `directlook.exe` Media Foundation `/DELAYLOAD`).
- **[`byahmadammar/scoop-bucket`](https://github.com/byahmadammar/scoop-bucket)** — Automated CI-verified Scoop bucket distributing `clipaegis`, `buildreap`, and `aegisfiles` with pinned `SHA-256` manifests.
- **[`byahmadammar/rustyfiles-ce`](https://github.com/byahmadammar/rustyfiles-ce)** — Upstream integration and PR staging fork *(for the standalone Portable release, see **[AegisFiles](https://github.com/byahmadammar/aegisfiles)**)*.

**Focus Areas:** `Rust` · `Win32 & NTFS Internals` · `Applied Cryptography & Privacy` · `AI Agent & MCP Tooling` · `Data Integrity & Crash Recovery` · `Arabic / BiDi Systems`
