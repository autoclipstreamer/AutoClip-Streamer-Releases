<div align="center">
  <h1>AutoClip Streamer</h1>
  <h2>Local AI Clip Studio + 24/7 RTMP Rerun Streamer on Your GPU</h2>
  <h3>Turn Twitch, Kick, YouTube &amp; OBS streams into 9:16 Shorts — AND run a 24/7 rerun channel for $0/mo cloud fees.</h3>
  <p>Zero cloud uploads · Zero minute caps · Zero $50–$150/mo rerun subscriptions</p>
  <p>
    <a href="https://autoclipstreamer.com/en/">Website</a> ·
    <a href="https://github.com/autoclipstreamer/AutoClip-Streamer-Releases/releases/latest/download/AutoClip_Streamer_Portable.zip">Download v1.7.1 (207.5 MB)</a> ·
    <a href="https://autoclipstreamer.com/en/#rerun-247">24/7 Reruns</a> ·
    <a href="#why-local">vs Opus Clip</a> ·
    <a href="https://x.com/AutoClipApp">X (@AutoClipApp)</a>
  </p>
  <p><sub><strong>🇬🇧 English</strong> · <a href="README_ES.md">🇪🇸 Español</a></sub></p>
  <p>
    <img src="https://img.shields.io/github/v/release/autoclipstreamer/AutoClip-Streamer-Releases?style=flat-square&label=release" alt="Latest release" />
    <img src="https://img.shields.io/github/downloads/autoclipstreamer/AutoClip-Streamer-Releases/total?style=flat-square&label=downloads" alt="Total downloads" />
    <img src="https://img.shields.io/badge/platform-Windows%2010%2F11%20(64--bit)-blue?style=flat-square" alt="Windows 10/11" />
  </p>
</div>

---

## 📡 Local 24/7 RTMP Rerun Streamer (AlwaysOn Alternative — $0/mo)

Stream your archived broadcasts around the clock to **Twitch, YouTube Live, or Kick** right from your Windows PC — **without paying $50–$150/mo for cloud rerun servers** and **100% Twitch-ToS-safe** (zero automated Twitch VOD downloading).

- **OBS Folders + YouTube Playlists:** loop local `.mp4/.mkv/.mov/.webm` folders or paste your own YouTube playlist URL (rolling ~2-video disk cache prefetches next video and prunes old ones automatically).
- **Smart Pause (PRO):** auto-pauses and resumes your 24/7 rerun whenever your main Twitch channel goes live.
- **Auto-Skip & Uniform CBR:** skip Starting Soon / BRB intros & outros on the fly, normalize to constant `720p30` or `1080p30` (2s keyframes, BT.709, NVENC/AMF/QSV/x264), and auto-reconnect on network drops.
- **Windows DPAPI Security:** optional encrypted per-user Stream Key storage (never plaintext, always redacted from logs).

| Feature | AutoClip Streamer Local (v1.7.1) | Cloud Rerun Services (e.g., AlwaysOn) |
| :--- | :--- | :--- |
| **Monthly Cloud Fee** | **$0/mo** (Free 30m test · €49.90 lifetime) | $50–$150/mo ($600–$1,800/yr) |
| **Sources** | Local OBS folders + YouTube playlists | Cloud server scraping |
| **Twitch ToS Safety** | **100% safe (local sources)** | Risk of Twitch IP/VOD blocks |
| **Smart Pause** | **Yes (main channel live check)** | Higher tiers only |

---

## ⚡ AI Vertical Auto-Clipper (Opus Clip Alternative)

- **100% On-Device GPU Pipeline:** Faster-Whisper transcription + acoustic climax scoring + NVIDIA CUDA/NVENC & AMD AMF encoding. Zero upload wait times, zero API keys.
- **Smart 9:16 Framing (Zero Blur):** automatic Full-Cam `fill_crop` or `Split-Cam` (facecam top + gameplay bottom) with explicit **Rec. 709 (BT.709)** color accuracy.
- **OBS Multi-Track Audio:** transcribe only your isolated mic track (Track 2), then remix game + mic cleanly on export.
- **Instant Wi-Fi QR Phone Transfer:** send full-quality 1080p clips straight to iOS/Android Camera Roll with one QR scan.

---

## 🚀 Quick Start (Windows 10/11 64-bit)

```powershell
# Option 1: Direct portable ZIP (unzip & run, no installer)
# https://github.com/autoclipstreamer/AutoClip-Streamer-Releases/releases/latest/download/AutoClip_Streamer_Portable.zip

# Option 2: WinGet
winget install AutoClip.AutoClipStreamer
```

- **Latest Release:** `v1.7.1` (`207.5 MB`)
- **SHA-256:** `dc1321fc974a45b756306cc94284a60648fd19893f12a96672885283050ae3b6`
- **Official Website:** https://autoclipstreamer.com/en/
