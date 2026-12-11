# Plexa Apps

Official installable apps for **Plexa** ([plexa.live](https://plexa.live)) —
the web music player for searching, streaming and discovering music.

This repository exists so anyone can download the apps without needing
access to the Plexa source code: **binaries are published here as
[GitHub Releases](https://github.com/plexamusic/plexa-apps/releases),
while the Plexa source code lives in a separate private repository.**

## Download — Windows

1. Open the [latest release](https://github.com/plexamusic/plexa-apps/releases/latest).
2. Download `Plexa-Setup-<version>-x64.exe` and run the installer
   (desktop + Start Menu shortcuts are created), or grab
   `Plexa-Portable-<version>-x64.exe` to run without installing.
3. Launch **Plexa** and sign in as usual.

> The installer is currently unsigned, so Windows SmartScreen may show a
> “Windows protected your PC” prompt on first run — choose
> **More info → Run anyway**.

Sign-in data is kept per user under `%APPDATA%\Plexa` and survives
restarts and upgrades. An internet connection is required for playback,
same as the web app (streams are served from plexa.live).

## Releases

| Version | Windows installer | Portable |
|---|---|---|
| See [Releases](https://github.com/plexamusic/plexa-apps/releases) | `Plexa-Setup-*-x64.exe` | `Plexa-Portable-*-x64.exe` |

Prefer not to install anything? Use the web app at
[plexa.live](https://plexa.live) — it works in any modern browser and
can also be installed as a PWA.
