# AttestMedia

Makers of **[Attest](https://attest.media)** (`attest.`), a 12 MB native Rust Windows 11 instant-replay game clipper, clip library, and first-try Discord 20 MB compressor.

## Why Attest exists

- **12.23 MB total across 3 native Rust binaries** (`attest.exe`, `attest-daemon.exe`, `attest-cli.exe`), zero Chromium / Electron / WebView2.
- **1.6 MB standby RAM** (`0.4 MB` idle trim), **10.6 MB active 1080p60 DiskRing recording** (measured on Windows 11, Radeon 890M, 3 audio tracks), **0 MB UI RAM when closed**, `6 ms` daemon start, `15.5x` realtime GPU encoding (`h264_amf`, NVENC, Quick Sync).
- **Verifiably zero-network capture daemon:** `attest-daemon.exe` imports 28 standard Windows system DLLs with zero networking DLLs (`winhttp.dll`, `ws2_32.dll`, `wininet.dll` absent) and zero global input hooks (`SetWindowsHookExW` absent). Verify it yourself with [`AttestMedia/attest/verify-attest.ps1`](https://github.com/AttestMedia/attest/blob/main/verify-attest.ps1).
- **Always-armed Windows Graphics Capture:** survives Alt-Tab, UAC prompts, sleep, and monitor-2 Netflix/Spotify DRM without turning off.
- **4 isolated WASAPI audio tracks + smart app picker:** separates Game, Mic, Discord, and Music without virtual audio cables, and auto-hides 19 noisy RGB/utility apps (`iCUE`, `LGHUB`, `ArmouryCrate`, `Razer`, etc.).
- **Free forever core:** 5-minute 1080p60 instant replay, first-try Discord 20 MB & 10 MB compression, Outbox drag-and-drop, and in-place Medal/Outplayed/ShadowPlay folder indexing with zero login wall, zero watermarks, and zero ads. Optional Pro is GBP 14 once across up to 3 Windows 11 PCs.

## Links

- **Website & Download:** [attest.media](https://attest.media) | [attest.media/download](https://attest.media/download)
- **Zero-Upload Browser Discord 20 MB Compressor:** [attest.media/compress](https://attest.media/compress)
- **Bug Tracker, Release Checksums & PE Verification Script:** [AttestMedia/attest](https://github.com/AttestMedia/attest)
- **WinGet Package Submission:** `microsoft/winget-pkgs` PR [#503746](https://github.com/microsoft/winget-pkgs/pull/503746) (`AttestMedia.Attest` v1.3.3, validation passed, awaiting moderator merge)
- **Support:** `support@attest.media` | **X:** [@AttestMedia](https://x.com/AttestMedia)
