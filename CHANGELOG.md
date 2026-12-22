# Developer preview notes

## 0.2.0 — 22 December 2026

**Synced lyrics on the lock screen.** Follow a line above the player in Single, or put the lyrics beside a spinning record in Sleeve. Switch layouts, change timing mode, hide the lyrics, pause or scrub from the bottom bar.

- Enable the experimental player in Lock Screen settings. Choose online lyrics for Music or Spotify, or import a timed LRC file. Online lookup sends song titles and artist names to LRCLIB. Availability and word timing vary by track.
- Anyone nearby can see the current track and lyrics and use enabled playback controls while locked. Press a key for macOS sign-in. Passwords and Touch ID stay with macOS.
- Stale partial downloads clear from the notch. The Focus indicator has been removed.

[Try the silent demo](https://n0tch.alvinyeboah.com/#lock) · [Privacy](https://n0tch.alvinyeboah.com/privacy)

Apple Silicon, macOS 14 or later. Signed with Developer ID and notarized by Apple. The lock screen uses private macOS interfaces. Physical unlock and pointer behavior on this build remain unverified.

## 0.1.1 — 4 November 2026

- **Updates inside the app.** n0tch checks for a new version once a day and offers to install it. Choose Update & Restart and it downloads, verifies and replaces itself in a few seconds. It installs only a download that is signed by the same developer, notarized by Apple and newer than the running app. Right-click the notch → Check for Updates…, or Settings → About. Turn the daily check off there if you prefer.
- Fixed "100%" wrapping onto two lines in the expanded header while charging, and the Focus (Do Not Disturb) icon being squeezed toward the physical notch. The Focus icon now sits beside the clock.

If you installed 0.1.0, download this version once by hand. From here on, updates arrive inside n0tch.

## 0.1.0 — 4 November 2026

First public developer preview.

- The line around the notch for volume, brightness, charging, battery warnings (30, 20, 10, 5 percent) and timers.
- A frosted now-playing card with cover, progress, favorite (Apple Music), previous, play/pause, next and an output picker.
- A spinning record above the lock screen while music plays (experimental).
- Download progress for Safari, Chrome and Firefox.
- The shelf, with AirDrop and drag-out.
- Activities through the `n0tch` command, with Claude Code and Codex hooks.
- Focus indicator, timers and one Settings window.

Supports Apple Silicon Macs running macOS 14 or later.
