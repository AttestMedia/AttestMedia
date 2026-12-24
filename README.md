# AttestMedia

Makers of **[Attest](https://attest.media)** (`attest.`), a lightweight native Rust instant-replay game clipper, local clip library, and MP4 compressor for Windows 11.

## What Attest does

- **Native Windows 11 app (no Electron / WebView2):** Three compiled Rust executables (`attest.exe`, `attest-daemon.exe`, `attest-cli.exe`). Close the editor and keep replay armed in the background; `0 MB` studio UI RAM when closed.
- **Offline capture daemon:** `attest-daemon.exe` links zero networking DLLs (`winhttp.dll`, `ws2_32.dll`, `wininet.dll` absent) and zero global input hooks (`SetWindowsHookExW` absent). Audit any installed binary yourself with [`AttestMedia/attest/verify-attest.ps1`](https://github.com/AttestMedia/attest/blob/main/verify-attest.ps1).
- **Hardware GPU encoding:** Uses Windows Graphics Capture with hardware NVENC, AMD AMF, or Intel Quick Sync encoding.
- **Local MP4s sized for chat:** Trim a copy, keep the original quality or pick a 10 MB or 20 MB target (25 to 500 MB on Pro), keep your original untouched, and copy or drag the finished MP4 straight from the Outbox.
- **Free with no account, ads or watermark:** Up to 90 seconds of 1080p60 instant replay, trimming, middle cuts, 10 MB / 20 MB export targets, Outbox sharing, and reading existing Medal, Outplayed, ShadowPlay, and OBS clip folders in place. Optional **Attest Pro** adds up to 10 minutes of replay, your own length for each tap of the clip key, changing the sound mix across 4 separate audio tracks, 9:16 vertical reframe and Split-Cam, whole-clip speed presets, and 4K/120fps for £14.99 once across up to 3 Windows 11 PCs (or £2.99 for a 7-day pass).

## Links

- **Microsoft Store:** [Attest.](https://apps.microsoft.com/detail/9N9WWT290JZD)
- **Website & Download:** [attest.media](https://attest.media) | [attest.media/download](https://attest.media/download)
- **Zero-Upload Browser Discord Compressor:** [attest.media/compress](https://attest.media/compress)
- **Release Checksums, Bug Tracker & PE Audit Script:** [AttestMedia/attest](https://github.com/AttestMedia/attest)
- **Channels:** [YouTube](https://www.youtube.com/@AttestMedia) | [X](https://x.com/AttestMedia) | [TikTok](https://www.tiktok.com/@attest.media) | [Instagram](https://www.instagram.com/attest.media/)
- **Support:** `support@attest.media`
