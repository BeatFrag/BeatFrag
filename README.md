<div align="center">

# 🎯 BeatFrag

**Automated Counter-Strike 2 fragmovie generator synced to music beats.**

[![Download Latest Release](https://img.shields.io/badge/Download-v1.0.0%20(Windows)-7c3aed?style=for-the-badge&logo=windows)](https://github.com/BeatFrag/BeatFrag/releases/latest)
[![YouTube](https://img.shields.io/badge/YouTube-@BeatFrag--app-FF0000?style=for-the-badge&logo=youtube)](https://www.youtube.com/@BeatFrag-app)
[![TikTok](https://img.shields.io/badge/TikTok-@beatfrag-000000?style=for-the-badge&logo=tiktok)](https://www.tiktok.com/@beatfrag.app)

</div>

---

## 📺 Video Tutorial (EN)

<div align="center">
  <a href="https://beatfrag.github.io/BeatFrag/#tutorial">
    <img src="docs/assets/tutorial_en_poster.jpg" alt="BeatFrag Full Video Tutorial (EN)" width="760" />
  </a>
  <br />
  <sub>Click to watch the full 4:43 walkthrough on the <a href="https://beatfrag.github.io/BeatFrag/#tutorial"><strong>BeatFrag Website</strong></a> or <a href="https://github.com/BeatFrag/BeatFrag/raw/main/docs/assets/tutorial_en.mp4"><strong>download the MP4 directly</strong></a>.</sub>
</div>

---

## ✨ Features

- **Automatic Kill Detection:** Reads kill timestamps directly from local **Medal** clip metadata or **CS2 Game State Integration (GSI)** — no manual demo scrubbing required.
- **Beat-Synced Montage:** Analyzes your audio track's tempo and bass drops to automatically align every kill with the beat.
- **Pro Render Export (TikTok & YouTube Ready):**
  - **4:3 (`1920×1440` @ 60 FPS):** Preserves full CS2 stretched FOV and HUD while triggering higher bitrate profiles on TikTok.
  - **9:16 (`1440×2560` @ 60 FPS) & 16:9 (`1920×1080` @ 60 FPS):** Built-in aspect ratio presets without stretching.
  - **Post-Processing Pipeline:** High-FPS frame blending (`tmix`), subtle color correction, sharpening (`CAS`), anti-banding micro-grain, and `BT.709` color tagging.
- **Multi-Language Interface:** Full support for **English**, **Polish (Polski)**, and **Russian (Русский)**.
- **Standalone & Local:** Runs 100% locally on your PC — no account, subscription, or cloud uploads.

---

## 🚀 Quick Start (Windows)

1. Go to the **[Releases](https://github.com/BeatFrag/BeatFrag/releases/latest)** page and download **`BeatFrag_Release.zip`**.
2. Extract the entire archive to a folder (e.g., `C:\BeatFrag`).
3. Run **`BeatFrag.exe`**.
   > **Note on Windows SmartScreen:** Because the executable is not signed with a commercial certificate, Windows may display *"Windows protected your PC"*. Click **More info → Run anyway**.
4. Select your CS2 clips folder (e.g., Medal clips) and an audio track (`.mp3` / `.wav`), choose your aspect ratio, and click **Export**.

---

## ⚙️ Requirements

- **OS:** Windows 10 / Windows 11 (64-bit)
- **Clips:** CS2 highlights recorded via **Medal** (with kill markers) or standard `.mp4` clips via **CS2 GSI**
- **Dependencies:** None (Python runtime and FFmpeg are bundled inside the release)

---

## 📫 Feedback & Bug Reports

Found a bug or have a feature request? Open an **[Issue](https://github.com/BeatFrag/BeatFrag/issues)** and attach your `app.log` file (located in `%AppData%\BeatFrag\app.log`) so it can be fixed quickly.

---

## 📄 License

Distributed under the **MIT License**. See `LICENSE` for more information.
