<p align="center">
  <img src="docs/icon.png" width="132" alt="miniset app icon">
</p>

<h1 align="center">miniset</h1>

<p align="center">
  <strong>Stage-ready setlists for Ableton Live 12 — run the show from any browser.</strong><br>
  <em>A self-contained setlist controller: one Max for Live device, a zero-dependency web server inside it, and a phone-sized mixer on every bandmate's screen.</em>
</p>

<p align="center">
  <a href="https://github.com/SammyJai-Lab/miniset-releases/releases/latest"><img src="https://img.shields.io/badge/version-2.7.0-blue?style=flat-square" alt="version 2.7.0"></a>
  <img src="https://img.shields.io/badge/macOS-13%2B-lightgrey?style=flat-square&logo=apple&logoColor=white" alt="macOS 13+">
  <img src="https://img.shields.io/badge/Ableton%20Live-12-black?style=flat-square&logo=abletonlive&logoColor=white" alt="Ableton Live 12">
  <img src="https://img.shields.io/badge/license-Proprietary-orange?style=flat-square" alt="Proprietary licence">
  <img src="https://img.shields.io/badge/dependencies-0-brightgreen?style=flat-square" alt="zero dependencies">
  <img src="https://img.shields.io/badge/tests-passing-brightgreen?style=flat-square" alt="tests passing">
</p>

<p align="center">
  <a href="https://github.com/SammyJai-Lab/miniset-releases/releases/latest"><img src="https://img.shields.io/badge/Download%20the%20installer-.pkg-2ea44f?style=for-the-badge&logo=apple&logoColor=white" alt="Download the installer"></a>
  &nbsp;
  <a href="MANUAL.md"><img src="https://img.shields.io/badge/Read%20the-manual-blue?style=for-the-badge&logo=readthedocs&logoColor=white" alt="Read the manual"></a>
</p>

> **This repository is the download site.** It holds the macOS installer and the
> uninstaller, and the application's *Settings → App update* card reads the latest
> release from here. Each installer package carries the full source of the app it
> installs.

---

## Screenshots

<p align="center">
  <img src="docs/screenshots/desktop-setlist.png" alt="Setlist view — songs, sections, transport" width="49.2%">
  <img src="docs/screenshots/desktop-performance.png" alt="Performance view — section tiles, next song, patches" width="49.2%">
  <br>
  <em>Setlist &amp; performance views (desktop)</em>
  <br><br>
  <img src="docs/screenshots/desktop-mixer-main.png" alt="Mixer console — strips, buses, scene chips" width="71.5%">
  <img src="docs/screenshots/phone-mixer.png" alt="Phone mixer — one-strip personal monitoring layout" width="23.5%">
  <br>
  <em>Mixer console with saved scenes, and the phone one-strip monitoring layout</em>
</p>

## What you get

- 🎛️ **Setlist & performance views** — songs, sections, transitions, loops, quick-play, a GO button
- 📱 **Any device, no app** — phones, tablets and laptops just open a web page on the same Wi-Fi
- 🎚️ **Mixer with personal monitoring** — Live's group hierarchy, per-person in-ear mixes, fader gestures, per-device undo/redo
- 🎸 **Guitar patches** — `+PATCHES` track clips become snapshot changes with a countdown
- 📜 **Lyrics** — one clip per line, follows the playhead
- 🎹 **Shared performance templates** — authored in the browser, stored with the set, recalled per device
- 🧭 **A notation cheat sheet built in** — the whole text notation, one click away in the app
- 🛰️ **OSC** — a clean address space for hardware controllers
- 🎨 **Yours** — name, theme, accent colour and icon are all set in Settings → Branding

## Install

1. **Download** `miniset-2.7.0.pkg` from the [latest release](https://github.com/SammyJai-Lab/miniset-releases/releases/latest).
2. **Open it** and follow the installer — review and accept the license, then confirm the
   administrator prompt (the package installs the app into `/Applications` and the
   Remote Script into your Ableton User Library).
   *On another Mac, Gatekeeper may block the first launch — right-click the `.pkg` → **Open**.*
3. **In Live**, enable the control surface once:
   **Settings → Link / Tempo / MIDI → Control Surface → miniset**, then (re)start Live.
4. **Click the menu-bar icon → Open Web UI** (or visit <http://127.0.0.1:8799>).

| Installed | Where |
|---|---|
| miniset.app (with its own Node runtime inside the bundle) | `/Applications` |
| miniset Remote Script | `~/Music/Ableton/User Library/Remote Scripts/miniset` |
| Settings, setlists, scenes | `~/.miniset` (never touched by upgrades) |

Nothing goes into `/usr/local`, your shell PATH, or any other software.

### Uninstall

Either use the **Uninstall miniset…** menu item or double-click `Uninstall.miniset.pkg`
from any release. Your data in `~/.miniset` is kept by default.

## Updates

Once installed, open **Settings → App update** in miniset itself: it checks the newest
release here, shows the release notes, and installs the new version with one administrator
prompt and an automatic restart. No need to come back to this page — though you always can.

The Max for Live device is **not** replaced by an update: it lives inside your Live set, so
re-drop it from the new download if a release ever requires a device change (rare; noted in
the release notes when it happens).

## Requirements

| | |
|---|---|
| OS | macOS 13 Ventura or later |
| Mac | Apple silicon (arm64) — the bundled Node runtime is `darwin-arm64` |
| DAW | Ableton Live 12 (Suite/Standard — any edition with Max for Live) |
| Devices | Anything with a browser on the same network |

## Documentation

- 📖 **[MANUAL.md](MANUAL.md)** — the full user guide: notation, mixer, scenes, patches, OSC, troubleshooting
- 📝 **[CHANGELOG.md](CHANGELOG.md)** — what changed in each release
- ⌨️ **Notation cheat sheet** — built into the app at `#/notation`
- ⚖️ **[LICENSE](LICENSE)** — proprietary licence (licensed, not sold)

## Release history

| Version | Date | Highlights |
|---|---|---|
| **[2.7.0](https://github.com/SammyJai-Lab/miniset-releases/releases/tag/v2.7.0)** | 2026-11-26 | In-app updater; one-click Live mode (Do Not Disturb + keep-awake) |
| [2.6.0](https://github.com/SammyJai-Lab/miniset-releases/releases/tag/v2.6.0) | 2026-11-05 | Concert-program setlist printing; correct version reporting; tooling hardening |
| [2.5.1](https://github.com/SammyJai-Lab/miniset-releases/releases/tag/v2.5.1) | 2026-10-14 | Copyleft licensing at the time; mixer fader grab fixes; README screenshots |
| [2.5.0](https://github.com/SammyJai-Lab/miniset-releases/releases/tag/v2.5.0) | 2026-10-12 | Mixer scenes, config backups, standalone hidden-member groups |
| [2.4.0](https://github.com/SammyJai-Lab/miniset-releases/releases/tag/v2.4.0) | 2026-10-12 | Mixer dB readouts match Live exactly; Apple-style UI redesign |
| [2.3.0](https://github.com/SammyJai-Lab/miniset-releases/releases/tag/v2.3.0) | 2026-10-08 | System view, branding, mixer multi-select |
| [2.2.2](https://github.com/SammyJai-Lab/miniset-releases/releases/tag/v2.2.2) | 2026-10-03 | Never auto-mute tracks; `M` is the real track mute |
| [2.2.1](https://github.com/SammyJai-Lab/miniset-releases/releases/tag/v2.2.1) | 2026-10-02 | Phone group fold button; orphaned groups re-parent |
| [2.2.0](https://github.com/SammyJai-Lab/miniset-releases/releases/tag/v2.2.0) | 2026-10-02 | Phone mixer, menu-bar app, time signature + metronome |
| [2.1.0](https://github.com/SammyJai-Lab/miniset-releases/releases/tag/v2.1.0) | 2026-09-28 | First release — setlist controller, web UI, OSC |

Every release carries two files: `miniset-<version>.pkg` (installer) and
`Uninstall.miniset.pkg`.

## License

miniset is proprietary software: licensed, not sold. Copyright © 2026 Samuel Lee,
all rights reserved. Each version is supplied for evaluation under a 7-day trial;
when the trial ends, continued use requires a licence. The software may not be
redistributed or resold, and comes with no warranty. The full notice is
[LICENSE](LICENSE).

Versions 2.5.1 to 2.7.0 were published under GPL-3.0; copies obtained then keep the
terms they shipped with. That text is kept as
[LICENSE-GPL-3.0-published-versions.txt](LICENSE-GPL-3.0-published-versions.txt).

<p align="center">
  <em>Built by Lazy Perfectionist Studios.</em>
</p>
