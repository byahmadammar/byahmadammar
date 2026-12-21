### Ahmed Ammar (`@byahmadammar`)

Systems & security-focused developer based in Egypt — building crash-hardened Rust desktop software, Win32/NTFS file-system tooling, and Arabic/RTL systems engineering.

---

### Flagship Project — [AegisFiles](https://github.com/byahmadammar/aegisfiles)

[![Latest Release](https://img.shields.io/github/v/release/byahmadammar/aegisfiles?label=AegisFiles&style=flat-square&color=2ea043)](https://github.com/byahmadammar/aegisfiles/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/byahmadammar/aegisfiles/total?label=Downloads&style=flat-square&color=0969da)](https://github.com/byahmadammar/aegisfiles/releases/latest)
[![Windows 10/11 x64 Portable](https://img.shields.io/badge/Windows%2010%2F11-x64%20Portable-0078d4?style=flat-square)](https://github.com/byahmadammar/aegisfiles)
[![License: MIT](https://img.shields.io/badge/License-MIT-f59e0b?style=flat-square)](https://github.com/byahmadammar/aegisfiles/blob/main/LICENSE)

**[AegisFiles](https://github.com/byahmadammar/aegisfiles)** — **Crash-Hardened, Zero-Footprint Portable File Manager for Windows 11** (`Rust` · `GPUI` · `Direct3D 11`), built on the MIT-licensed [`gelenmedya/rustyfiles`](https://github.com/gelenmedya/rustyfiles) engine:
- **Speed & Smart Arabic/RTL Search:** `~140 ms` warm window · `~1.0 ms` local `Everything` `WM_COPYDATA` IPC (`0` Everything binaries bundled) + automatic Native fallback · **Smart Arabic Normalization** (`أ/إ/آ/ٱ → ا`, `ة ↔ ه`, `ى ↔ ي`, tatweel, harakat — `12/12` `100%` hit parity).
- **Crash-Safe File Integrity:** Handle-bound Win32 Copy Undo (`VolumeSerial + FileIndex + SHA-256`, Recycle-Bin-only, zero silent permanent delete), transactional `.rnj` v2 rename & `.jrn` copy/move recovery journals, CRC32 `.rfaside.rec` archive staging, and Copy-only `SFTP`/`FTP` direct handle streaming.
- **Built-In Integrity & Forensics-Verified Isolation:** Constant-memory 64 KiB streaming `.sha256` sidecar verifier (`--ce-verify-sha256`), Portable Health Doctor (`--ce-doctor`), Windows 10/11 N & KN `/DELAYLOAD` support, and **`0` Registry / `0` `AppData` writes** verified across `6,928` air-gapped Windows Sandbox checks (`NTFS SACL 4656/4663` audited).
- **[⬇ Download Latest Portable ZIP (`v1.3.1`)](https://github.com/byahmadammar/aegisfiles/releases/latest)** · **`scoop install https://raw.githubusercontent.com/byahmadammar/aegisfiles/main/packaging/scoop/aegisfiles.json`**

---

### Upstream & Community Contributions
- **[`gelenmedya/rustyfiles`](https://github.com/gelenmedya/rustyfiles)** — Contributing upstream reliability and data-safety fixes (unreadable `tags.json` overwrite protection, FLAC tail-block encoding validation, Windows N/KN `directlook.exe` Media Foundation `/DELAYLOAD`).
- **[`byahmadammar/rustyfiles-ce`](https://github.com/byahmadammar/rustyfiles-ce)** — Upstream integration & PR staging fork *(for the standalone Portable release, see **[AegisFiles](https://github.com/byahmadammar/aegisfiles)**)*.

**Focus Areas:** `Rust` · `Win32 & NTFS Internals` · `Data Integrity & Crash Recovery` · `Application Security & Privacy` · `Arabic / BiDi Systems`

## Featured Release
- **[BuildReap](https://github.com/byahmadammar/buildreap)** (`v1.0.0`) — Safe portable Rust developer & AI model bloat reclaimer for Windows (GPU GUI, `ratatui` TUI, CLI & MCP server; SHA-256 dry-run plans, TOCTOU lock, junction escape immunity).
