# LiteWall Studio

An ultra-lightweight **Static & Live Wallpaper Engine + Desktop Overlays** for Windows 10 and 11, engineered for near-zero CPU, GPU, and RAM usage.

## Features

- **0% GPU Static Wallpapers** — Native `IDesktopWallpaper` integration with per-monitor selection, multi-DPI support, and Windows Lock Screen support.
- **Hardware-Accelerated Live Wallpapers** — Uses Windows Media Foundation (`MFPlay`) embedded behind desktop icons, with Fill/Fit/Stretch scaling and multi-monitor spanning.
- **Smart Auto-Pause** — Automatically pauses live playback when a fullscreen or maximized app is active, on battery power, or when the session is locked.
- **Desktop Overlays** — Independent, draggable, click-through-ready widgets:
  - **Desktop Watch** (`Modern Digital`, `Glass Pill`, `Minimal Typography`)
  - **Audio Spectrum Visualizer** (`Neon Bars`, `Dynamic Island Pill`, `Mirror Horizon`, `Beat Pulse Rings`) powered by WASAPI master peak metering
  - **Focus Timer & Glass Note** (Pomodoro countdown + custom desktop note)
  - **Display Text** (`Modern Hero`, `Editorial Serif`, `Glass Pill Banner`)
- **URL Wallpapers & Auto-Slideshow** — Apply images or videos directly from URLs and rotate wallpapers on a custom timer.
- **System Tray & Auto-Updater** — Minimizes cleanly to the system tray with live telemetry and checks GitHub Releases for automatic updates.

## Installation

1. Download **`LiteWall_Setup.exe`** from [Releases](https://github.com/N0NVW3/LiteWall/releases).
2. Run the installer (installs to `C:\Program Files\LiteWall Studio`, stores settings and cache in `C:\ProgramData\LiteWall`, and registers in Windows Installed Apps).

### Requirements
- Windows 10 / Windows 11 (64-bit)
- [.NET 9 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/9.0)

## Developer & Support

- **Developer:** NoName
- **GitHub:** [https://github.com/N0NVW3](https://github.com/N0NVW3)

## License

**All Rights Reserved © 2026 NoName** — see [LICENSE](LICENSE).

- **LiteWall_Setup.exe (Installer / App):** Free to download and use for personal use.
- **Source Code:** Proprietary — copying, modifying, or redistributing the source code without permission is not permitted.
