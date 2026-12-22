<p align="center"><img src="assets/n0tch.png" width="112" alt="n0tch"></p>

<h1 align="center">n0tch</h1>

<p align="center"><strong>The notch, finally useful.</strong><br>A native macOS app that turns the notch into now-playing controls, volume and brightness lines, download progress, a shelf, timers, and synced lyrics on your lock screen.</p>

<p align="center">
  <a href="https://n0tch.alvinyeboah.com">Website</a> ·
  <a href="https://github.com/alvinyeboah/n0tch/releases/latest">Download</a> ·
  <a href="CHANGELOG.md">Release notes</a> ·
  <a href="https://github.com/alvinyeboah/n0tch/issues">Feedback</a>
</p>

<p align="center">
  <img alt="Platform" src="https://img.shields.io/badge/macOS-14%2B-black">
  <img alt="Apple Silicon" src="https://img.shields.io/badge/Apple%20Silicon-arm64-black">
  <img alt="Built with" src="https://img.shields.io/badge/Swift%206-SwiftUI%20%2B%20AppKit-F05138">
  <img alt="Status" src="https://img.shields.io/badge/status-developer%20preview-d1362b">
</p>

n0tch is written in **Swift, SwiftUI and AppKit**. There is no web view, no account, no analytics and no telemetry. Optional online features include GitHub updates, Apple album artwork and LRCLIB lyrics.

> **Developer preview.** n0tch is early software shared for testing and feedback. Read [Status and known limits](#status-and-known-limits) first.

## Download and install

**Requirements:** a Mac with Apple Silicon and **macOS 14 or later**. The lock screen player is experimental.

1. Download `n0tch-0.2.0.dmg` from the [latest release](https://github.com/alvinyeboah/n0tch/releases/latest).
2. Open it and drag **n0tch** to **Applications**.
3. Open n0tch. When asked, allow **Accessibility** so it can handle the volume and brightness keys and scrolling over the notch.

Every release is signed with a Developer ID certificate and notarized by Apple. After this first install n0tch updates itself (Settings → About), so you never need to download it again. Verify a download with:

```bash
shasum -a 256 n0tch-0.2.0.dmg
```

and compare it with `SHA256SUMS` on the release page.

## What it does

| | |
| --- | --- |
| **The line** | Volume, brightness, charging, battery warnings (30, 20, 10 and 5 percent) and timers draw a line around the notch instead of a system pop-up. |
| **Now playing** | Hover the notch for a frosted card with cover, progress and large controls. Follows Apple Music, Spotify, browser tabs and anything else that reports what is playing. |
| **Lock screen lyrics** | Choose Single or Sleeve, switch line or word sync and control playback. Load a local LRC file or enable LRCLIB lookup. |
| **Downloads** | Safari, Chrome and Firefox downloads trace their own progress, with a one-click Show in Finder. |
| **The shelf** | Drop a file, image, link or text on the notch. Drag it back out or send it to AirDrop. Items clear after an hour unless pinned. |
| **Activities** | A small `n0tch` command and hooks for Claude Code and Codex let scripts, builds and AI agents draw on the notch. |
| **Timers** | Start a timer and watch the line drain around the notch. |
| **One Settings window** | Haptics, size, which features are on, and a plain explanation of every switch. |

## Privacy

Optional cover and lyric lookups send song titles and artist names to Apple and LRCLIB respectively. Read the [privacy details](https://n0tch.alvinyeboah.com/privacy).

## Security

See [SECURITY.md](SECURITY.md) and <https://n0tch.alvinyeboah.com/security>. Please report vulnerabilities privately.

## Status and known limits

- **Private macOS interfaces.** Now playing, brightness and the lock screen window use system interfaces with no public API. Apple can change them in any macOS update, which could switch a feature off. If one is missing, only that feature stops working.
- **The lock screen player is experimental.** Anyone nearby can see the song and lyrics and use enabled controls. Press a key for native macOS sign-in.
- **Apple Silicon only** for now, and macOS 14 or later.
- **Spotify** shows what is playing and play/pause works. Favoriting in Spotify is not wired up yet.
- Not independently audited. One person builds this.

## Feedback

Open an [issue](https://github.com/alvinyeboah/n0tch/issues/new/choose). Please do not include private information.

## Source and licence

n0tch is **closed source**. This repository holds public release information, downloads and feedback, not the application source. © Alvin Yeboah. All rights reserved. It is free to download and use.

macOS, Apple Silicon, Safari, Apple Music and Spotify are trademarks of their owners. n0tch is an independent project and is not affiliated with or endorsed by Apple, Spotify or any other company mentioned.
