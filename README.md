<div align="center">

<img src="./assets/icon.png" alt="ArgusView" width="84" height="84" />

<h1>ArgusView for Windows</h1>

<p><strong>Every camera. One clear view.</strong><br />
Universal multi-camera dashboard, on-device Local AI detection, and instant-rewind DVR for Windows 10 &amp; 11.</p>

<p>
  <a href="https://github.com/RobbieSanders/argusview-releases/releases/latest"><img src="https://img.shields.io/github/v/release/RobbieSanders/argusview-releases?label=Release&color=38bdf8&style=for-the-badge" alt="Latest Release" /></a>&nbsp;
  <img src="https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-1e293b?style=for-the-badge" alt="Windows 10 / 11 x64" />&nbsp;
  <img src="https://img.shields.io/badge/Local%20AI-On--Device-22c55e?style=for-the-badge" alt="On-Device Local AI" />&nbsp;
  <a href="https://robbiesanders.github.io/argusview-plugins"><img src="https://img.shields.io/badge/Plugins-Catalog-6366f1?style=for-the-badge" alt="Community Plugins" /></a>
</p>

<p>
  <a href="https://github.com/RobbieSanders/argusview-releases/releases/latest"><strong>⬇️ Download Windows Installer</strong></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://robbiesanders.github.io/argusview-plugins"><strong>🧩 Community Plugin Directory</strong></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://github.com/RobbieSanders/argusview-releases/issues"><strong>💬 Report an Issue</strong></a>
</p>

</div>

---

## Overview

**ArgusView** brings all of your home or small-business cameras together into a single fast, native Windows desktop application — mixing local IP cameras, ONVIF devices, smart-home hubs, and community brand plugins side by side without paying for cloud AI subscriptions.

### Key Features

| Feature | Details |
| :--- | :--- |
| **🖥️ Unified Multi-Camera Grid** | View cameras from multiple brands and sites together in **Spotlight**, **Auto**, **1 / 4 / 6 / 9** layouts with drag-and-drop ordering, favorites, per-source filtering, **Camera Patrol** auto-cycling, smooth digital zoom & pan, and up to 4 always-on-top **pop-out camera windows**. |
| **🧠 On-Device Local AI** | Runs **D-FINE-M** (high accuracy) and **YOLOX-s** (DirectML GPU accelerated) locally on your PC to detect **People, Vehicles, and Animals** across up to 6 cameras at once — complete with custom include/exclude detection zones, loitering alerts, and static-object filtering. No video is ever uploaded to any AI cloud. |
| **⏪ Instant Rewind (TimeShift DVR)** | Local rolling rewind buffer (5–60 minutes) on continuous streams with clickable timeline event markers, instant playback controls, PNG snapshots, and 1-click **MP4 clip export**. |
| **🔔 Smart Alert Popups & Webhooks** | Always-on-top picture-in-picture alert popups with live video, recorded clip, or snapshot previews, optional chimes & spoken alerts, per-camera snooze, quiet hours, Do Not Disturb, and **Home Assistant / ntfy / Discord / JSON webhooks**. |
| **🔌 Open Plugin Ecosystem** | Install free community connector plugins in one click from **Add camera → Cloud & brand plugins** (SHA-256 verified, isolated per-plugin worker processes, zero raw secrets written to disk). |
| **🔒 Privacy-First Design** | Local 6-digit PIN lock with configurable timeouts, Windows DPAPI encrypted credential vault, screen-capture/screen-share protection, and local loopback auth relays so camera passwords never appear on process command lines. |

---

## Supported Camera Sources

| Source Type | Protocol / Integration | Built-In? | Live, AI & DVR |
| :--- | :--- | :---: | :--- |
| **Local IP Cameras** *(Reolink, Tapo, Amcrest, Hikvision, Dahua, Axis, generic)* | ONVIF LAN Auto-Discovery (WS-Discovery, clock-skew sync, WS-Security & HTTP Digest) | ✅ Built-in | Full support |
| **Direct Stream URLs** | `rtsp://`, `rtsps://`, `http(s)://` HLS & MJPEG, `webrtc://` (WHEP) with stream probing & HD/SD sub-streams | ✅ Built-in | Full support |
| **Home Hubs & Stream Bridges** | Native 1-click discovery & in-place editing for **Home Assistant**, **Frigate NVR**, and **go2rtc** | ✅ Built-in | Full support |
| **Cloud & Brand Ecosystems** | Isolated community connector plugins (`*.avplugin`) via the built-in plugin browser | 🧩 1-click in-app | Per plugin |

---

## Installation & Quick Start

1. **Download the installer:** Grab the latest `ArgusView-Setup-*.exe` from the **[Releases page](https://github.com/RobbieSanders/argusview-releases/releases/latest)**.
   > **Windows SmartScreen Note:** Because beta installers are currently unsigned, Windows may display *"Windows protected your PC"*. Click **More info → Run anyway** to install.
2. **Create your local PIN:** Choose a 6-digit PIN to protect camera access on your PC. Your PIN and camera credentials are encrypted locally using Windows DPAPI.
3. **Add your cameras:** Click **Add your first camera** to:
   - Browse **Cloud & brand plugins** for 1-click community brand connectors,
   - Click **Scan my network** to auto-discover ONVIF cameras on your LAN,
   - **Connect a home hub** (Home Assistant, Frigate, or go2rtc), or
   - Paste any **RTSP / RTSPS / HLS / MJPEG / WebRTC** camera URL.

---

## Keyboard Shortcuts

Press **`?`** on any unlocked screen inside ArgusView to view the interactive shortcuts sheet at any time.

| Context | Shortcut | Action |
| :--- | :--- | :--- |
| **Live Camera View** | `F` or `F11` | Toggle full screen |
| | `H` / `M` / `D` | Toggle HD/SD · Mute/Unmute · Toggle Instant Rewind (DVR) |
| | `S` / `P` | Save PNG snapshot · Open always-on-top pop-out window |
| | `←` / `→` | Previous / Next camera |
| | `+` / `-` / `0` | Digital zoom in / out / reset |
| **DVR & Recorded Clips** | `Space` or `K` | Play / Pause |
| | `J` / `L` | Rewind 10s / Forward 10s |
| | `[` / `]` | Newer / Older event clip |
| **General** | `?` · `Esc` | Show keyboard shortcuts · Go back / exit full screen |

---

## Privacy, Security & Updates

- **Encrypted local storage:** Camera credentials, hub tokens, and plugin session tokens are encrypted at rest via Windows DPAPI (`safeStorage`) and never sent to any ArgusView server.
- **No command-line passwords:** Local RTSP and HTTP loopback relays inject credentials and Bearer tokens strictly in the main process.
- **Isolated plugins:** Community plugins run in dedicated child processes with per-source secret isolation and SHA-256 verification before installation.
- **Automatic updates:** ArgusView checks this repository for new releases automatically and notifies you when an update is ready — it never downloads or restarts without your click.

---

## System Requirements

- **Operating System:** Windows 10 or Windows 11 (64-bit / x64)
- **Memory:** 4 GB RAM minimum (8 GB+ recommended for multi-camera D-FINE-M Local AI)
- **Graphics (Optional):** DirectX 12 / DirectML GPU for hardware-accelerated video decoding and ~5 ms YOLOX AI inference
- **Network:** Local LAN access to your cameras, NVR, or home hub

---

<div align="center">

<sub>Created by <b>@1TickRob</b> · Looking for brand connectors? Visit the <a href="https://robbiesanders.github.io/argusview-plugins">Community Plugin Directory</a> · Found a bug? <a href="https://github.com/RobbieSanders/argusview-releases/issues">Open an issue</a>.</sub>

</div>
