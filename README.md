<div align="center">

<img src="./assets/icon.png" alt="ArgusView" width="88" height="88" />

# ArgusView for Windows

### Every camera. One clear view.

A modern, privacy-first multi-camera dashboard, offline Local AI detector, and instant-rewind DVR for Windows 10 & 11.

<p>
  <a href="https://github.com/RobbieSanders/argusview-releases/releases/latest"><img src="https://img.shields.io/github/v/release/RobbieSanders/argusview-releases?label=Latest%20Release&color=38bdf8&style=for-the-badge" alt="Latest Release" /></a>
  <img src="https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20(x64)-1e293b?style=for-the-badge&logo=windows" alt="Windows 10/11 x64" />
  <img src="https://img.shields.io/badge/Local%20AI-On--Device-22c55e?style=for-the-badge" alt="On-Device Local AI" />
  <a href="https://robbiesanders.github.io/argusview-plugins"><img src="https://img.shields.io/badge/Plugins-Community%20Catalog-6366f1?style=for-the-badge" alt="Community Plugins" /></a>
</p>

<br />

**[⬇️ Download Latest Windows Installer (`ArgusView-Setup.exe`)](https://github.com/RobbieSanders/argusview-releases/releases/latest)** &nbsp;&nbsp;•&nbsp;&nbsp; **[🧩 Browse Community Plugins](https://robbiesanders.github.io/argusview-plugins)**

</div>

---

## Why ArgusView?

| Feature | What It Does |
| :--- | :--- |
| **🖥️ Unified Multi-Camera Dashboard** | Mix cameras from different brands and networks in one sleek dark-glass view. Supports **Spotlight**, **Auto**, **1 / 4 / 6 / 9** grids, drag-and-drop reordering, favorites, source filtering, Camera Patrol auto-cycling, digital zoom/pan, and always-on-top **pop-out windows**. |
| **🧠 On-Device Local AI Detection** | Local **D-FINE-M** (high accuracy) & **YOLOX-s** (DirectML GPU accelerated) models detect **People, Vehicles, and Animals** across up to 6 cameras simultaneously right on your PC — with custom include/exclude detection zones, loitering alerts, static-object filtering, and **no video sent to any AI cloud**. |
| **⏪ Instant Rewind (TimeShift DVR)** | Rolling local rewind buffer (5–60 minutes) on any continuous stream, timeline event markers, and 1-click **MP4 clip export** & PNG snapshots. |
| **🔔 Always-On-Top Alert Popups** | Compact picture-in-picture alert popups over games, videos, or work with live video/clip preview, chime/spoken alerts, 1-click snooze, quiet hours, Do Not Disturb, and **Home Assistant / ntfy / Discord / JSON webhooks**. |
| **🔒 Privacy-First Security** | Local 6-digit PIN lock with configurable timeout, Windows DPAPI credential encryption, screen-capture protection, and loopback auth relays so camera passwords never appear on process command lines. |
| **🔌 Open Plugin Ecosystem** | Connect additional camera brands and smart-home security systems in one click from the built-in **Cloud & brand plugins** browser — each plugin runs in its own isolated process with SHA-256 verification. |

---

## Supported Camera Sources

| Source Type | Protocol / Method | Built-In? | Live + AI + DVR |
| :--- | :--- | :---: | :--- |
| **IP Cameras (Reolink, Tapo, Amcrest, Hikvision, Dahua, Axis, etc.)** | ONVIF LAN Auto-Discovery (WS-Discovery + SOAP/Digest) | ✅ Built-in | Full support |
| **Any RTSP / RTSPS / HLS / MJPEG / WebRTC Camera** | Direct stream URL with stream probe & HD/SD sub-streams | ✅ Built-in | Full support |
| **Home Assistant / Frigate NVR / go2rtc** | Native 1-click bridge discovery & live sync | ✅ Built-in | Full support |
| **Additional Brands & Security Systems** | Free community connector plugins (`*.avplugin`) | 🧩 1-click in-app | Per plugin |

---

## Quick Start (3 Steps)

1. **Install:** Download and run **`ArgusView-Setup-*.exe`** from the **[Latest Release](https://github.com/RobbieSanders/argusview-releases/releases/latest)**.
   > **Note on Windows SmartScreen:** While beta builds are unsigned, Windows Defender SmartScreen may show *"Windows protected your PC"*. Click **More info → Run anyway** to proceed.
2. **Create Your Local PIN:** Choose a 6-digit PIN to protect camera access on your PC (stored encrypted locally via Windows DPAPI).
3. **Add Your Cameras:** Click **Add your first camera** to browse 1-click **Cloud & brand plugins**, scan your LAN via **ONVIF**, connect a **Home Assistant / Frigate / go2rtc** hub, or paste any **RTSP / RTSPS** stream URL.

---

## System Requirements

- **OS:** Windows 10 or Windows 11 (64-bit / x64)
- **RAM:** 4 GB minimum (8 GB+ recommended for multi-camera D-FINE-M Local AI)
- **GPU (Optional):** DirectX 12 / DirectML GPU for hardware-accelerated video decoding and ~5 ms YOLOX AI inference
- **Updates:** Built-in automatic update notifications via GitHub Releases (never downloads or restarts without your confirmation)

---

<div align="center">

<sub>Built by <b>@1TickRob</b> · Releases &amp; auto-update feed for ArgusView Desktop · Need a brand connector? Visit the <a href="https://robbiesanders.github.io/argusview-plugins">Community Plugin Directory</a>.</sub>

</div>
