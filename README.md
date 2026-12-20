<p align="center">
  <img src="assets/banner.svg" alt="AirPlay — Hardware-accelerated iPhone mirroring for Windows 10/11" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/1mrne/Airplay.py/actions/workflows/ci.yml"><img src="https://github.com/1mrne/Airplay.py/actions/workflows/ci.yml/badge.svg" alt="CI" /></a>
  <img src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-0078D4?logo=windows&logoColor=white" alt="Windows 10/11" />
  <img src="https://img.shields.io/badge/python-3.11%2B-3776AB?logo=python&logoColor=white" alt="Python 3.11+" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-4CC38A" alt="MIT License" /></a>
  <a href="https://github.com/1mrne/Airplay.py/releases/latest"><img src="https://img.shields.io/github/v/release/1mrne/Airplay.py?color=2E2E32&label=release" alt="Latest Release" /></a>
</p>

<p align="center">
  <a href="#features">Features</a> &bull;
  <a href="#installation">Installation</a> &bull;
  <a href="#mirroring-modes">Modes</a> &bull;
  <a href="#keyboard-shortcuts">Shortcuts</a> &bull;
  <a href="#architecture">Architecture</a> &bull;
  <a href="#troubleshooting">Troubleshooting</a>
</p>

---

## Features

- **Silent USB Direct (No AirPlay / No Bonjour):** Streams native **HEVC + 48 kHz AAC-ELD** directly over USB-C via Apple CoreDevice `DisplayService` (`pymobiledevice3`) into an in-process GStreamer `NVDEC` / `D3D11` pipeline.
- **Instant Replay (`Ctrl+Shift+R`):** Rolling 20-second IDR-aligned compressed HEVC + audio buffer saved with zero video re-encoding (`-c:v copy`, exact VFR timestamps).
- **Occlusion-Free Frame Grab (`Ctrl+S`):** Extracts the newest full-resolution PNG straight from the live HEVC stream in Silent USB Direct (falls back to window capture in AirPlay modes).
- **Zero-CPU Direct MP4 Recording (`Ctrl+R`):** Direct HEVC stream copy in Silent USB Direct (immune to overlapping or moved windows), and GPU-accelerated **DXGI `ddagrab` + `h264_nvenc`** (with automatic fallback) in AirPlay modes.
- **USB Silent Snapshot (`Ctrl+Shift+S`):** Captures a raw PNG over USB via Apple DVT without starting screen mirroring.
- **Modern Windows Pipelines:** Low-latency `wasapi2sink` audio (hot-plug safe, automatic fallback to `wasapisink`), native `iphlpapi` network and USB-C detection (locale-independent, zero polling subprocesses), and an instant-render PySide6 dark-graphite UI.
- **Built-in Discovery & Network Doctor:** Fixed AirPlay ports, Wi-Fi MAC derivation, active mDNS boosting, WinRT BLE proximity beacon, and one-click elevated network repair.

---

## Installation

### Option 1: One-Click Windows Installer (Recommended)

1. Download **`AirPlay-Setup.exe`** from the [**Latest Release**](https://github.com/1mrne/Airplay.py/releases/latest).
2. Run it and click **Install / Update**.

The bootstrapper automatically installs and configures:
- Latest **AirPlay** source from this repository
- **Python 3.12** (if not already installed), `.venv`, and Python dependencies
- **UxPlay + GStreamer** hardware decoder runtime
- **FFmpeg** via `winget` (for MP4 recording & 20s Replay)
- **Apple Devices** USB driver check (`usbmuxd`)
- **AirPlay** Desktop & Start Menu shortcuts

> Re-running `AirPlay-Setup.exe` updates your installation in place while preserving your `captures/`, `logs/`, and settings.

### Option 2: Manual / Developer Setup

**Prerequisites:** Windows 10/11 (x64), Python 3.11+ (3.12 recommended), and **Apple Devices** (Microsoft Store) or **iTunes** (for USB driver / Bonjour).

```powershell
git clone https://github.com/1mrne/Airplay.py.git
cd Airplay.py
python -m venv .venv
.\.venv\Scripts\pip install -r requirements.txt
```

Launch with no console window (double-click **`Launch AirPlay.vbs`** or run):

```powershell
.\.venv\Scripts\pythonw.exe AirPlay.pyw
```

Create Desktop (`AirPlay.lnk`) & Start Menu shortcuts (double-click **`Create Desktop Launcher.bat`** or run):

```powershell
powershell -ExecutionPolicy Bypass -File .\update_desktop_shortcut.ps1
```

Run the test suite:

```powershell
.\.venv\Scripts\pip install pytest
.\.venv\Scripts\python.exe -m pytest -v
```

---

## Mirroring Modes

| Mode | Connection | Best For |
| :--- | :--- | :--- |
| **Silent USB Direct** | USB-C (Apple CoreDevice `DisplayService`) | Zero AirPlay/Bonjour setup, lowest overhead, occlusion-free recording & 20s Replay |
| **Auto** | Prefers USB-C, falls back to Wi-Fi | Plug-and-play everyday mirroring via AirPlay |
| **USB-C Wired Only** | USB-C tether (`usbmuxd` / AirPlay) | Lowest-latency AirPlay over cable |
| **Wi-Fi Wireless Only** | Local Wi-Fi / LAN | Cable-free mirroring with active mDNS & BLE discovery |

**Video Profiles & Decoders:** Supports `1080p Native (60 fps)`, `1440p Crisp (60 fps)`, and `4K Retina Supersampled (3840x2160@60)` with `NVDEC` (zero-delay RTX), `Direct3D 11 (DXVA)`, or `Auto` decoding, plus `Moonlight Ultra-Low`, `Low-Latency`, `Balanced`, and `Cinema` latency presets.

---

## Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `Ctrl+Enter` | Start / Stop Receiver |
| `Ctrl+S` | Screenshot (Native HEVC frame in USB Direct / Window PNG in AirPlay) |
| `Ctrl+Shift+S` | USB Silent Snapshot (raw DVT PNG without mirroring) |
| `Ctrl+R` | Start / Stop MP4 Recording |
| `Ctrl+Shift+R` | Save Replay (last 20s, Silent USB Direct) |
| `Ctrl+O` | Open Captures Folder |
| `Ctrl+B` | Boost mDNS Discovery (AirPlay modes) |
| `F11` | Toggle Fullscreen on the mirrored iPhone window (`Esc` to exit) |

---

## Architecture

```mermaid
flowchart LR
  iPhone["iPhone / iPad"] -->|USB-C CoreDevice| USB["usb_quicktime_backend.py<br/>(HEVC + AAC-ELD)"]
  iPhone -->|AirPlay Wi-Fi / USB| UXP["uxplay_backend.py<br/>(UxPlay subprocess)"]

  USB --> MUX["stream_muxer.py<br/>(20s Replay, Frame Grab, Direct MP4)"]
  USB --> GST["GStreamer Pipeline<br/>(NVDEC / D3D11 + WASAPI2)"]
  UXP --> GST

  DISC["discovery_helper.py<br/>(mDNS + BLE Beacon)"] -.-> UXP
  DOC["network_doctor.py<br/>(Diagnostics & Repair)"] -.-> DISC
  CAP["capture_manager.py<br/>(DDAGrab / NVENC / mss)"] --> OUT[("captures/")]
  MUX --> OUT

  UI["app.py<br/>(PySide6 UI)"] --- USB
  UI --- UXP
  UI --- CAP
  UI --- WIN["win32_helpers.py<br/>(iphlpapi, F11, ACLs)"]
```

### Project Structure

| File / Directory | Purpose |
| :--- | :--- |
| `AirPlay.pyw` | Console-free Windows entrypoint with rotating crash logging |
| `app.py` | Main PySide6 GUI, tray integration, IPC single-instance guard, and live telemetry |
| `usb_quicktime_backend.py` | Silent USB Direct engine (CoreDevice `DisplayService` + RTP reassembly + GStreamer) |
| `uxplay_backend.py` | Asynchronous UxPlay process wrapper, live log parser, and WASAPI2/D3D11 config |
| `stream_muxer.py` | Zero-copy HEVC MPEG-TS + AAC-ELD Matroska muxer, replay ring buffer, direct recorder |
| `capture_manager.py` | Window detection, PNG screenshots (`mss`/Pillow), and FFmpeg MP4 recording |
| `discovery_helper.py` | Fixed ports, Wi-Fi MAC derivation, active mDNS booster, and WinRT BLE beacon |
| `network_doctor.py` | Locale-independent Windows network diagnostics, USB-C detection, and repair |
| `engine_installer.py` | HTTPS runtime downloader/verifier for UxPlay, GStreamer, and Bonjour checks |
| `win32_helpers.py` | 64-bit-safe ctypes helpers (`iphlpapi` port checks, fullscreen manager, ACLs) |
| `installer/` | Native .NET Framework WinForms setup bootstrapper (`SetupBootstrapper.cs`) |
| `tests/` | Unit test suite covering backends, muxer, discovery, capture, and Win32 helpers |

---

## Building the Installer Yourself

Uses Windows' built-in `.NET Framework 4.x` compiler (`csc.exe`) — no Visual Studio or extra SDK required:

```powershell
powershell -ExecutionPolicy Bypass -File .\build_installer.ps1
```

Outputs `dist\AirPlay-Setup.exe` (~45 KB) and copies it to your Desktop.

---

## Troubleshooting

- **iPhone not detected over USB:** Unlock your iPhone, tap **Trust This Computer**, and ensure **Apple Devices** (Microsoft Store) or **iTunes** is installed so `usbmuxd` is running.
- **AirPlay receiver not showing in Control Center:** Confirm both devices are on the same network (not a guest/AP-isolated SSID), press **`Ctrl+B`** to boost mDNS discovery, or run the built-in **Network Doctor** tab.
- **Recording or Replay unavailable:** Ensure `ffmpeg.exe` is installed (e.g., `winget install Gyan.FFmpeg`) and available on `PATH`.
- **Crash or startup logs:** Check `logs\airplay_crash.log` in the application folder.

---

## Contributing & Security

- Contributions are welcome — please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a PR.
- To report a security issue privately, see [SECURITY.md](SECURITY.md).

## Acknowledgements

AirPlay builds on the work of excellent open-source projects:
[UxPlay](https://github.com/FDH2/UxPlay) / [uxplay-windows](https://github.com/leapbtw/uxplay-windows),
[pymobiledevice3](https://github.com/doronz88/pymobiledevice3),
[GStreamer](https://gstreamer.freedesktop.org/),
[FFmpeg](https://ffmpeg.org/), and
[PySide6](https://doc.qt.io/qtforpython-6/).

*AirPlay and iPhone are trademarks of Apple Inc. This project is independent and not affiliated with or endorsed by Apple Inc.*

## License

Released under the [MIT License](LICENSE).
