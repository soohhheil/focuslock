<div align="center">

<img src="src-tauri/icons/icon.png" alt="Focus Lock Icon" width="84" />

# Focus Lock

**A lightweight Windows focus timer that flips the usual screen locker on its head: work completely free, then step away when your screen locks for a break.**

[![Built with Rust](https://img.shields.io/badge/Rust-1.80%2B-orange?logo=rust&logoColor=white)](#build)
[![Tauri v2](https://img.shields.io/badge/Tauri-v2-24C8DB?logo=tauri&logoColor=white)](#architecture)
[![Platform](https://img.shields.io/badge/Windows-10%20%2F%2011-0078D6?logo=windows&logoColor=white)](#)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

[فارسی (Persian README)](README.fa.md) · [Features](#features) · [Modes](#normal-vs-hard-mode) · [Shortcuts](#shortcuts--cli) · [Build](#build)

</div>

---

## Why Focus Lock?

Most productivity apps block distractions while you're trying to work, yet leave you glued to your chair for hours. **Focus Lock** takes the opposite approach:

- **During Work:** Your PC stays 100% free — only a tiny, customizable floating timer sits quietly on top.
- **During Breaks:** Every monitor locks behind a calm, frosted-glass overlay over your own Windows desktop wallpaper, the fullscreen lock window covers the taskbar, and escape shortcuts (`Win`, `Alt+Tab`, `Alt+Esc`, `Ctrl+Esc`, `Alt+F4`, `PrintScreen`, `Alt+Space`, Menu key) are intercepted via a native `WH_KEYBOARD_LL` hook so you actually stand up and rest.

---

## Features

| Area | What you get |
| --- | --- |
| **Uncluttered Floating Widget** | Compact `236×124` card with status dot, cycle counter, crisp clock, and slim progress bar — zero visual clutter. |
| **Resize & Background-Only Opacity** | Drag the bottom-left grip (`75%–180%`) or use sliders. Lowering opacity (`0%–100%`) fades **only** the background and border while keeping the clock 100% sharp. |
| **Borderless & Click-Through** | Toggle borderless mode (or slide opacity to `0%`) to leave only the floating clock and progress bar. Enable **Click-Through** so mouse clicks pass right through to apps underneath — hold **`Alt`** anytime to grab or move the widget. |
| **Live Editing Mid-Session** | Adjust remaining time (`-5m / -1m / +1m / +5m` or exact minutes) and upcoming cycle settings from inside the widget **without** resetting your current cycle. |
| **30s Pre-Break Warning** | Plays a chime and turns amber 30 seconds before break lock — even if you have the live settings drawer open. In borderless mode, the clock blinks gently so you're never caught off guard. |
| **Multi-Monitor Independent Lock** | Every extended monitor renders its own independent, centered rest timer card (while duplicated displays are automatically deduplicated to avoid overlapping). |
| **Frosted Desktop Wallpaper** | Reads your current Windows wallpaper (`SPI_GETDESKWALLPAPER`) and displays it softly blurred behind the rest screen card. |
| **Layout-Independent Words** | Typing `skip` or `unlock` works identically whether your Windows keyboard layout is English or Persian. |

---

## Normal vs Hard Mode

Choose how strict your session should be before clicking **Start**:

- **Normal Mode** — Full flexibility: live-edit remaining minutes, pause both work and break timers, skip straight to break or skip out of a break, stop the session, or close freely.
- **Hard Mode** — Commitment lock: times are locked once started. No live time edits, no stop, no skip, and no break pause. Closing the app (or typing `unlock`) opens your chosen **Hard Exit Challenge**:
  1. **40-Character Random Code** — Paste disabled; any typo generates a brand-new code.
  2. **4 Sequential Math Problems** — Multi-step arithmetic; one mistake resets back to step 1.
  3. **20-Second Continuous Hold** — Hold the emergency button without releasing for 20 full seconds.

The session ends after the final work cycle — there is no trailing break after the last work interval.

**Website blocking (Hard Mode only):** in the setup screen you can list up to 10 sites (for example `instagram.com, youtube.com`) to block during a Hard session. Focus Lock maps each site (and its `www.` variant) to `127.0.0.1` in the Windows hosts file when the session starts, so the site cannot be opened in any browser, and removes the block when the session ends, when the app quits, or on the next startup — a site is never left blocked. Blocking `youtube.com` also blocks `youtu.be` short links and `youtube-nocookie.com` embeds. One limitation: a video that is already playing when the session starts is not stopped — its stream comes from `*.googlevideo.com` subdomains, which a hosts file cannot wildcard — so close the tab; the video cannot be reopened during the session. Writing the hosts file needs administrator rights, so run the app with **Run as administrator**; if the block cannot be applied, a Hard session with sites configured refuses to start instead of silently not blocking anything.

---

## Shortcuts & CLI

### Keyboard Shortcuts

| Context | Input | Action |
| --- | --- | --- |
| **Setup** | `Enter` | Start session |
| **Work Widget** | `Space` / `⏸` | Pause or resume work timer |
| **Work Widget** | Hold `Alt` | Temporarily suspend Click-Through to drag or click |
| **Break Screen** *(Normal)* | `Space` / `skip` | Pause break / end break early |
| **Work or Break** | `unlock` | Quit immediately *(Normal)* or open Exit Challenge *(Hard)* |

### Command-Line Flags

Both GNU-style (`--work`) and PowerShell-style (`-Work`) flags are supported:

```powershell
.\dist\FocusLock.exe --work 45 --break 10 --cycles 3 --start
```

| Flag | Meaning | Default |
| --- | --- | --- |
| `--work` / `-Work` | Work interval in minutes (`1–240`) | Saved or `30` |
| `--break` / `-Break` | Break interval in minutes (`1–120`) | Saved or `5` |
| `--cycles` / `-Cycles` | Number of focus cycles (`1–24`) | Saved or `4` |
| `--start` / `-Start` | Skip setup screen and start immediately | Off |
| `--unlock` / `-Unlock` | Keyword to quit (or open challenge in Hard Mode) (`""` disables) | `unlock` |
| `--skip-word` / `-SkipWord` | Keyword to skip a break (`""` disables) | `skip` |

Settings are persisted to `%APPDATA%\FocusLock\settings.json`, written as plain UTF-8. Reading is BOM-tolerant for settings files written by the original PowerShell version.

---

## Architecture

- **Backend (`src-tauri/src/`)**: Rust + **Tauri v2** + `windows` crate (`WH_KEYBOARD_LL`, `SPI_GETDESKWALLPAPER`, `MessageBeep`, `Monitor` enumeration).
- **Frontend (`ui/`)**: Zero-bundler vanilla HTML/CSS/JS running inside Windows WebView2 (no `node_modules` required).

---

## Build

Requires **Rust** (`stable-x86_64-pc-windows-msvc`) and Windows 10/11 (WebView2 Runtime).

```powershell
# Run unit tests
cd src-tauri
cargo test

# Build the portable standalone executable into dist\FocusLock.exe
cd ..
.\Build-Exe.bat

# Build the NSIS installer instead (requires the Tauri CLI)
.\Build-Installer.bat
```

---

## Limitations

- During a break, the low-level keyboard hook blocks the `Win` key itself — so `Win+D`, `Win+Tab`, `Win+R`, `Win+E` and `Win+L` never reach Windows — plus `Alt+Tab`, `Alt+Esc`, `Ctrl+Esc`, `Alt+F4`, `PrintScreen`, `Alt+Space` and the Menu/Apps key. `Ctrl+Shift+Esc` is blocked because `Esc` with `Ctrl` held is intercepted.
- Windows protects `Ctrl+Alt+Del` at the OS level; no standard user-mode application can intercept it (it is the secure attention sequence). Focus Lock makes distraction costly, not impossible.

MIT Licensed · [Persian Documentation](README.fa.md)
