[English](README.md) | [日本語](README.ja.md)

# Gauge Box

Turn an iPhone or iPad into a live instrument panel for your Mac — and a set of buttons that control it.

**➡️ [Download the latest release](https://github.com/EVAtiter/GaugeBox-release/releases/latest)**

Gauge Box comes in two parts:

| Part | Where to get it |
| --- | --- |
| **Gauge Box for Mac** (this repository) — the settings app and the background agent that measures your Mac and runs the buttons | Here (Homebrew or the zip below) |
| **Gauge Box for iPhone / iPad** — the panel | [App Store](https://apps.apple.com/app/gauge-box/id6839270591) |

The iPhone / iPad app has a demo mode, so you can try every screen without a Mac.

## Features

- **Your Mac's vitals on an iPhone or iPad** — CPU (total / user / system), memory and swap, disk read / write and free space, network down / up, ping, thermal state, battery, uptime, GPU load, Neural Engine (ANE) load, power draw (whole Mac / SoC / other / GPU), CPU and GPU temperatures, volume and mute, now playing, and the busiest processes. Values update every second. Memory is counted the same way as Activity Monitor. Values a given Mac can't measure show "—" with the reason.
- **28 instruments** — ring and bar gauges, value tiles, line charts, memory and disk, command output, labels, digital and analog clocks, buttons and button grids, connection status, needle gauges (horizontal, square, round, and a large twin-needle gauge), liquid meters, Nixie tubes and a Nixie clock, a VU meter, dot-matrix charts / meters / numbers / clock, a system monitor, a process list, a media player, and a volume slider. A Smart Stack cycles several instruments in one spot, and page buttons switch pages.
- **Lay it out your way** — the editor in the Mac app places instruments on a 12 × 6 (iPhone) or 12 × 9 (iPad) grid, with an optional separate portrait layout. Change the surface, corner radius, font, size, and colors per page or per instrument. Live Preview shows unsaved edits on the connected device. Pages can be exported, imported, and created from templates (a Tachometer template is included).
- **Buttons that control your Mac** — 17 action types: open an app / URL / file, run a shell command, run a Shortcut, press a key combination, type text, macros, turn off the display, lock the screen, sleep, volume, media control, AppleScript, run in turn, toggles (Keep Awake, Mute, or your own on / off actions, with the current state shown on the button), and switch device pages. Buttons can use SF Symbols or your own images, and show whether each run succeeded. The iPhone / iPad only sends a button's ID — what it does is stored on your Mac.
- **USB or Wi-Fi** — connects over USB when the cable is plugged in and over Wi-Fi otherwise, switching automatically and reconnecting after sleep.
- **Secure pairing** — scan the QR code shown on the Mac and confirm the matching code on both screens (USB-connected devices can pair without the QR code). Traffic is encrypted and only paired devices can connect.
- **Made to sit on a desk** — keeps the screen awake while showing the panel (can be turned off), shifts the picture slightly to prevent burn-in, dims when idle or at night, and can return to the home page after a while.
- **English and Japanese** — follows the system language. VoiceOver reads each instrument's name and value on iPhone / iPad.

## Requirements

- Mac: macOS 15 Sequoia or later, Apple Silicon (arm64) only
- iPhone / iPad: iOS 18 / iPadOS 18 or later

## Installation

### Homebrew

```
brew install --cask EVAtiter/tap/gauge-box
```

> If Homebrew refuses to load the tap because it is not trusted,
> run `brew trust --cask EVAtiter/tap/gauge-box` first.

### Manual

1. Download `GaugeBox-<version>.zip` from [Releases](https://github.com/EVAtiter/GaugeBox-release/releases/latest)
2. Unzip and move `Gauge Box.app` to `/Applications`

The app is signed with a Developer ID and notarized by Apple. It runs without App Sandbox, which it needs to read GPU, power, and temperature data, talk to iPhone / iPad over USB, and run your buttons' actions.

## Getting started

1. Open **Gauge Box** on your Mac and register the agent on the **Status** page. If macOS asks, allow it in System Settings → General → Login Items. The agent starts at login and has no menu bar icon.
2. On the **Devices** page, click **Add Device (QR)**.
3. On your iPhone or iPad, open Gauge Box, tap **Pair with a Mac**, scan the QR code, and confirm that the codes match.
4. Edit pages and buttons on the **Layouts** and **Actions** pages. Saved changes appear on the device right away.

### Permissions

- **Login Items** — to run the agent in the background (macOS may ask when you register it).
- **Accessibility** (for Gauge Box Agent) — only for "key combination", "type text", and "media control" buttons.
- **Automation** — when an AppleScript button controls another app.
- **Local Network** (Mac and iPhone / iPad) — to connect over Wi-Fi.
- **Camera** (iPhone / iPad) — to scan the pairing QR code.

## Uninstall

- From the app: **General** → **Uninstall Gauge Box…** removes the settings, pairing keys, and permission records (you can choose to keep your own page templates), then moves the app to the Trash.
- With Homebrew: `brew uninstall --zap --cask gauge-box` removes the same things.

## Privacy

Gauge Box collects no personal data and sends nothing to any server. Your Mac talks only to the iPhone / iPad you paired, over USB or your local network. Settings stay on your Mac; pairing keys are kept in the Keychain.

## Support

- Questions, bug reports, and requests: [GitHub Discussions](https://github.com/EVAtiter/GaugeBox-release/discussions)

---

Copyright © 2026 EVA Titer. All rights reserved.
