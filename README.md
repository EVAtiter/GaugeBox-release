[English](README.md) | [日本語](README.ja.md)

# Gauge Box

Turn an iPhone or iPad into a live instrument panel for your Mac — and a set of buttons that control it.

<img src="images/en-home-iphone.jpg" width="100%" alt="Clock, CPU, memory, ping, CPU history, network and disk instruments">

Gauge Box comes in two parts: Gauge Box Station for the Mac you watch, and an app that shows the panel:

| Part | Where to get it |
| --- | --- |
| **Gauge Box Station** (for Mac, this repository) — the settings app and the background agent that measures your Mac and runs the buttons | ➡️ [Download the latest release](https://github.com/EVAtiter/GaugeBox-release/releases/latest) (or install with [Homebrew](#homebrew)) |
| **Gauge Box for iPhone / iPad** — the panel | [App Store](https://apps.apple.com/app/gauge-box/id6839270591) |
| **Gauge Box Plus** — pages as windows on the Mac desktop, from several Macs at once (a separate app) | App Store (link added after release) |

The iPhone / iPad app has a demo mode, so you can try every screen without a Mac.

## Features

- **Your Mac's vitals on an iPhone or iPad** — CPU (total / user / system), memory and swap, disk read / write and free space, network down / up, ping, thermal state, battery, uptime, GPU load, Neural Engine (ANE) load, power draw (whole Mac / SoC / other / GPU), CPU and GPU temperatures, volume and mute, now playing, the busiest processes, and the space used on each volume (1.4.0 or later). It can also show the CPU, memory, and storage of the iPhone / iPad itself (iPhone / iPad app 1.1.0 or later) and its battery level (1.4.0 or later). Values update every second. Memory is counted the same way as Activity Monitor. Values a given Mac can't measure show "—" with the reason.
- **35 instruments** — ring and bar gauges, value tiles, line charts, memory and disk, command output, labels, digital and analog clocks, buttons and button grids, connection status and a Mac switcher, needle gauges (horizontal, square, round, round 2, and a large twin-needle gauge), liquid meters, Nixie tubes and a Nixie clock, LED digits and an LED clock, a VU meter, dot-matrix charts / meters / gauges / numbers / clock, a system monitor, a process list, USB port status, a volume list (1.4.0 or later), a media player, and a volume slider. A Smart Stack cycles several instruments in one spot, and page buttons switch pages.
- **Lay it out your way** — the editor in the Mac app places instruments on a 12 × 6 (iPhone) or 12 × 9 (iPad and iPhone Duo; iPhone Duo from 1.3.0) grid, with an optional separate portrait layout. Change the surface, corner radius, font, size, and colors per page or per instrument. Live Preview shows unsaved edits on the connected device. Pages can be exported, imported, and created from templates (a Tachometer template is included).
- **Buttons that control your Mac** — 17 action types: open an app / URL / file, run a shell command, run a Shortcut, press a key combination, type text, macros, turn off the display, lock the screen, sleep, volume, media control, AppleScript, run in turn, toggles (Keep Awake, Mute, or your own on / off actions, with the current state shown on the button), and switch device pages. Buttons can use SF Symbols or your own images, and show whether each run succeeded. The iPhone / iPad only sends a button's ID — what it does is stored on your Mac.
- **On the Mac desktop as windows** — with Gauge Box Plus (a separate app with its own in-app purchase), each page opens in its own borderless window. Place windows anywhere, size them from 50% to 100%, and keep them Always on Top or Pin to Wallpaper; they come back in the same place next time. Gauge Box Plus stays connected to several Macs at once, and each window shows its own Mac. It needs Gauge Box Station 1.3.0 or later and connects over your local network only.
- **USB or Wi-Fi** — connects over USB when the cable is plugged in and over Wi-Fi otherwise, switching automatically and reconnecting after sleep.
- **Secure pairing** — scan the QR code shown on the Mac and confirm the matching code on both screens (USB-connected devices can pair without the QR code). Traffic is encrypted and only paired devices can connect.
- **More than one Mac** — pair one iPhone or iPad with several Macs and switch between them from Settings, the Connection Status instrument, or a button. Only the Mac you choose is shown, and each Mac keeps its own layout (iPhone / iPad app 1.3.0 or later; every Mac you switch between needs Gauge Box Station 1.3.0 or later).
- **Made to sit on a desk** — keeps the screen awake while showing the panel (can be turned off), shifts the picture slightly to prevent burn-in, dims when idle (you choose how long), while disconnected from the Mac, or at night (you choose how dim in Gauge Box Station, 1.4.0 or later), and can return to the home page after a while.
- **English and Japanese** — follows the system language. VoiceOver reads each instrument's name and value on iPhone / iPad.

## Screenshots

A Tachometer page (iPhone)

<img src="images/en-tacho-iphone.jpg" width="100%" alt="A tachometer with a GPU sub-gauge, power and temperature bars, a Nixie tube clock, and power and fuel gauges">

Buttons that control your Mac (iPhone)

<img src="images/en-buttons-iphone.jpg" width="100%" alt="Buttons for Finder, Terminal, Safari, Screenshot, Home, and Lock">

Original instruments (iPad)

<img src="images/en-instruments-ipad.jpg" width="100%" alt="A tachometer, needle gauges, a VU meter, a Nixie tube clock, LED digits, a liquid meter, and a dot-matrix chart and clock on an iPad">

All screenshots were taken in Demo Mode, so a “Demo” badge appears in the top-left corner.

## Requirements

- Mac: macOS 15 Sequoia or later, Apple Silicon (arm64) only
- iPhone / iPad: iOS 18 / iPadOS 18 or later
- Gauge Box Plus: macOS 15 Sequoia or later, Apple Silicon (arm64) only; it connects to Gauge Box Station 1.3.0 or later

## Installation

### Homebrew

```
brew install --cask EVAtiter/tap/gauge-box
```

> If Homebrew refuses to load the tap because it is not trusted,
> run `brew trust --cask EVAtiter/tap/gauge-box` first.

### Manual

1. Download `GaugeBoxStation-<version>.zip` from [Releases](https://github.com/EVAtiter/GaugeBox-release/releases/latest)
2. Unzip and move `Gauge Box Station.app` to `/Applications`

### Updating

- **Homebrew**: `brew upgrade --cask gauge-box`
- **Manual**: download the new zip and replace `Gauge Box Station.app` in `/Applications`

After updating, open Gauge Box Station once. The agent normally switches to the new version by itself.

> **To be safe**: in rare cases, the agent may not switch to the new version. Before updating, click **Unregister** in the agent section of the **Settings** page; after updating, open the new Gauge Box Station and click **Register**. Your settings and pairings are kept. If the agent still doesn't switch, restart your Mac.

The app is signed with a Developer ID and notarized by Apple. It runs without App Sandbox, which it needs to read GPU, power, and temperature data, talk to iPhone / iPad over USB, and run your buttons' actions.

## Getting started

1. Open **Gauge Box Station** on your Mac and register the agent on the **Settings** page. If macOS asks, allow it in System Settings → General → Login Items. The agent starts at login and has no menu bar icon.
2. On the **Devices** page, click **Add Device (QR)**.
3. On your iPhone or iPad, open Gauge Box, tap **Pair with a Mac**, scan the QR code, and confirm that the codes match.
4. Edit pages and buttons on the **Layouts** and **Actions** pages. Saved changes appear on the device right away.

### Pairing Gauge Box Plus

Gauge Box Plus can't scan a QR code, so you paste the code instead. Pair once for each Mac you want to watch. To watch the Mac you are using, install Gauge Box Station on the same Mac.

1. On the **Devices** page of Gauge Box Station, click **Add Device (QR)**, then **Copy Code**.
2. In Gauge Box Plus, open **Settings** → **Station**, paste the code into the Pairing field, click **Pairing**, and confirm the matching code in Gauge Box Station.
3. In **Settings** → **Pages**, check the pages to show. Each opens in its own window.

### Permissions

- **Login Items** — to run the agent in the background (macOS may ask when you register it).
- **Accessibility** (for Gauge Box Agent) — only for "key combination", "type text", and "media control" buttons.
- **Automation** — when an AppleScript button controls another app.
- **Local Network** (Mac and iPhone / iPad) — to connect over Wi-Fi.
- **Camera** (iPhone / iPad) — to scan the pairing QR code.
- **Local Network** (Gauge Box Plus) — to accept the connection from Gauge Box Station.

## Uninstall

- From the app: **Settings** → **Uninstall Gauge Box Station…** removes the settings, pairing keys, and permission records (you can choose to keep your own page templates), then moves the app to the Trash.
- With Homebrew: `brew uninstall --zap --cask gauge-box` removes the same things.

## Privacy

Gauge Box collects no personal data and sends nothing to any server. Your Mac talks only to the iPhone / iPad and Gauge Box Plus you paired, over USB or your local network. Settings stay on your Mac; pairing keys are kept in the Keychain.

## Support

- Questions, bug reports, and requests: [GitHub Discussions](https://github.com/EVAtiter/GaugeBox-release/discussions)

---

Copyright © 2026-2027 EVA Titer. All rights reserved.
