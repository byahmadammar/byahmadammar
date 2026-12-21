### Ahmed Ammar (`@byahmadammar`)

Systems & security-focused developer based in Egypt — building crash-hardened Rust desktop software, applied cryptography & privacy tooling, Win32/NTFS file-system engines, AI agent MCP infrastructure, and Arabic/RTL systems engineering.

---

### Flagship Projects

<table>
<tr>
<td colspan="2" valign="top">

#### [ClipAegis](https://github.com/byahmadammar/clipaegis)
**Zero-Cloud `DPAPI + AES-256-GCM` Windows Clipboard Vault, 65-Rule Secret Firewall & AI-Safe MCP Server** (`Rust` · `egui` GPU · `WinRT OCR` · `CLI` · `MCP`)

[![Latest Release](https://img.shields.io/github/v/release/byahmadammar/clipaegis?label=ClipAegis&style=flat-square&color=06B6D4)](https://github.com/byahmadammar/clipaegis/releases/latest) [![Downloads](https://img.shields.io/github/downloads/byahmadammar/clipaegis/total?label=Downloads&style=flat-square&color=0969da)](https://github.com/byahmadammar/clipaegis/releases/latest) [![MCP Ready](https://img.shields.io/badge/MCP-Mandatory%20Redaction-6366F1?style=flat-square)](https://github.com/byahmadammar/clipaegis#mcp-server-setup-1-line) [![License: MIT](https://img.shields.io/badge/License-MIT-f59e0b?style=flat-square)](https://github.com/byahmadammar/clipaegis/blob/main/LICENSE)

- **Hardware/User-Bound Vault & `<10 ms` Armed Panic Wipe:** 256-bit CSPRNG master key wrapped via Windows `CryptProtectData` (`CRYPTPROTECT_UI_FORBIDDEN`), 24-byte `CAEGIS01` header bound as `AES-256-GCM` AAD, fresh 96-bit nonce per save, single-writer mutex lock, atomic `MoveFileExW(MOVEFILE_WRITE_THROUGH)` commits, and armed double-press `Ctrl+Alt+Backspace` cryptographic erasure (`0` `%APPDATA%` footprint).
- **65-Rule Secret Firewall, Password-Manager Shield & Smart Paste:** Blocks API keys, cloud tokens, JWTs, PEM/OpenSSH keys, DB & URL basic-auth credentials, 2048-word BIP-39 mnemonics, Luhn payment cards, and OTPs in RAM (**`0` disk writes** + sequence-guarded 30s OS clipboard auto-clear) while honoring Bitwarden, 1Password, KeePassXC & Win11 exclusion flags; `Ctrl+Shift+R` scrubs live clipboard secrets, `utm_*`/`fbclid` trackers, and `C:\Users\<name>\` → `[USER]` paths.
- **100% Offline WinRT OCR, Bilingual EN/AR GPU UI & Fail-Closed MCP:** Local `Windows.Media.Ocr` screenshot extraction (with OCR secret blocking), native `egui` dark UI with live English / العربية RTL & normalized Arabic search, and dual-framing **`clipaegis mcp`** server guaranteeing `0` raw secret bytes ever cross `stdio`.
- **[⬇ Download Portable ZIP (`v1.0.0`)](https://github.com/byahmadammar/clipaegis/releases/latest)**  
  `scoop bucket add byahmadammar https://github.com/byahmadammar/scoop-bucket && scoop install clipaegis`  
  `claude mcp add clipaegis -- clipaegis mcp`

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### [BuildReap](https://github.com/byahmadammar/buildreap)
**Safe Developer & AI Model Bloat Reclaimer for Windows** (`Rust` · `egui` GPU · `ratatui` TUI · `CLI` · `MCP`)

[![Latest Release](https://img.shields.io/github/v/release/byahmadammar/buildreap?label=BuildReap&style=flat-square&color=10B981)](https://github.com/byahmadammar/buildreap/releases/latest) [![Downloads](https://img.shields.io/github/downloads/byahmadammar/buildreap/total?label=Downloads&style=flat-square&color=0969da)](https://github.com/byahmadammar/buildreap/releases/latest) [![MCP Ready](https://img.shields.io/badge/MCP-Claude%20%7C%20Cursor%20%7C%20Codex-6366F1?style=flat-square)](https://github.com/byahmadammar/buildreap#mcp-server-setup-1-line) [![License: MIT](https://img.shields.io/badge/License-MIT-f59e0b?style=flat-square)](https://github.com/byahmadammar/buildreap/blob/main/LICENSE)

- **58+ Verified Artifact & AI Cache Rules:** Requires *both* a sibling manifest and internal tool marker, plus detects HuggingFace, Ollama, LM Studio `.gguf`, PyTorch, `uv`, `pnpm`, `cargo`, `nuget`, and `gradle` bloat.
- **Mathematical Filesystem Safety:** NTFS hardlink-deduplicated physical savings (`GetCompressedFileSizeW` + file IDs), Active-Project Shield (Win32 locks, dirty Git, `keep_list.json`), SHA-256 dry-run plans with TOCTOU lock, and NTFS junction escape immunity across Fast Purge & Recycle Bin.
- **4-in-1 Single Binary + Bilingual EN/AR:** Native GPU dashboard with live English / العربية RTL toggle, interactive TUI, CLI, and stdio **MCP JSON-RPC 2.0 server** (`0` telemetry).
- **[⬇ Download Portable ZIP (`v1.0.0`)](https://github.com/byahmadammar/buildreap/releases/latest)**  
  `claude mcp add buildreap -- buildreap mcp`  
  `scoop install byahmadammar/buildreap`

</td>
<td width="50%" valign="top">

#### [AegisFiles](https://github.com/byahmadammar/aegisfiles)
**Crash-Hardened, Zero-Footprint Portable File Manager for Windows 11** (`Rust` · `GPUI` · `Direct3D 11`)

[![Latest Release](https://img.shields.io/github/v/release/byahmadammar/aegisfiles?label=AegisFiles&style=flat-square&color=2ea043)](https://github.com/byahmadammar/aegisfiles/releases/latest) [![Downloads](https://img.shields.io/github/downloads/byahmadammar/aegisfiles/total?label=Downloads&style=flat-square&color=0969da)](https://github.com/byahmadammar/aegisfiles/releases/latest) [![Windows 10/11 x64 Portable](https://img.shields.io/badge/Windows%2010%2F11-x64%20Portable-0078d4?style=flat-square)](https://github.com/byahmadammar/aegisfiles) [![License: MIT](https://img.shields.io/badge/License-MIT-f59e0b?style=flat-square)](https://github.com/byahmadammar/aegisfiles/blob/main/LICENSE)

- **Speed & Smart Arabic/RTL Search:** `~140 ms` warm window · `~1.0 ms` local `Everything` `WM_COPYDATA` IPC (`0` Everything binaries bundled) + automatic Native fallback · **Smart Arabic Normalization** (`أ/إ/آ/ٱ → ا`, `ة ↔ ه`, `ى ↔ ي`, tatweel, harakat — `12/12` `100%` hit parity).
- **Crash-Safe File Integrity:** Handle-bound Win32 Copy Undo (`VolumeSerial + FileIndex + SHA-256`, Recycle-Bin-only, zero silent permanent delete), transactional `.rnj` v2 rename & `.jrn` copy/move recovery journals, CRC32 `.rfaside.rec` archive staging, and Copy-only `SFTP`/`FTP` direct handle streaming.
- **Forensics-Verified Isolation:** Constant-memory 64 KiB streaming `.sha256` sidecar verifier (`--ce-verify-sha256`), Portable Health Doctor (`--ce-doctor`), Windows N/KN `/DELAYLOAD`, and **`0` Registry / `0` `AppData` writes** across `6,928` air-gapped Sandbox checks.
- **[⬇ Download Portable ZIP (`v1.3.1`)](https://github.com/byahmadammar/aegisfiles/releases/latest)**  
  `scoop install byahmadammar/aegisfiles`

</td>
</tr>
</table>

---

### Upstream & Community Contributions
- **[`gelenmedya/rustyfiles`](https://github.com/gelenmedya/rustyfiles)** — Contributing upstream reliability and data-safety fixes (unreadable `tags.json` overwrite protection, FLAC tail-block encoding validation, Windows N/KN `directlook.exe` Media Foundation `/DELAYLOAD`).
- **[`byahmadammar/rustyfiles-ce`](https://github.com/byahmadammar/rustyfiles-ce)** — Upstream integration & PR staging fork *(for the standalone Portable release, see **[AegisFiles](https://github.com/byahmadammar/aegisfiles)**)*.

**Focus Areas:** `Rust` · `Win32 & NTFS Internals` · `Applied Cryptography & Privacy` · `AI Agent & MCP Tooling` · `Data Integrity & Crash Recovery` · `Arabic / BiDi Systems`
