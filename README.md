<h1 align="center">fileo</h1>

<p align="center">
  A fast, native file manager and dock for Windows 11 (64-bit). It replaces File Explorer, finds any file on any
  drive as you type, and puts a Start menu, your apps and live widgets in a dock at the bottom of the screen.
</p>

<p align="center"><a href="https://github.com/bahrawyX/fileo-releases/releases/latest"><b>⬇ Download the latest version</b></a></p>

<p align="center">Free for Windows 11 (64-bit). No account, no ads, no telemetry.</p>

![fileo's Home with the dock below it: Start, pinned and open apps, now playing, weather, prayer times, processor, volume, Wi-Fi and Bluetooth, clipboard and the clock](screenshot.png)

This repository only hosts the installers.

## What you get

- **Instant search** over every file on every drive, with filters (`ext:pdf`, `size:>1gb`, `dm:week`) and
  `content:word` to search inside text, code, Word, Excel and PowerPoint files.
- **A file manager** with tabs, split view, zip files that open like folders, undo, and Quick Look (Space) for
  pictures, PDFs, code, songs and videos.
- **Folders open in fileo** everywhere Windows would open File Explorer, and other apps' Open dialogs use fileo to
  pick a file.
- **A dock** in place of the taskbar: a Start menu, pinned and open apps with live window previews, and widgets for
  now playing, weather, calendar, per-app volume, clipboard history, USB eject and more, in 13 themes.
- **Soft interface sounds** and spring animations, each of which you can turn off.
- **Light**: native Rust (Win32 and Direct2D). fileo.exe is 1.3 MB and the whole installer under 1 MB.

## Install

1. Download **`fileo-x.y.z-setup.exe`** from the [latest release](https://github.com/bahrawyX/fileo-releases/releases/latest).
2. Run it. If Windows says **"Windows protected your PC"**, click **More info → Run anyway** (the installer is not
   code-signed yet).
3. No admin is needed: fileo installs for your account only. It starts with Windows and the dock appears right away.

Folders opening in fileo, picking files for other apps, starting with Windows and sounds in every app can each be
switched off in fileo's Settings, General.

The faster index service (it reads the NTFS file table directly and stays current while fileo is closed) is
optional: press **Install service** on fileo's Home. That is the only time fileo asks for admin.

fileo doesn't update itself yet. To update, run the newer installer; it replaces the old version and keeps your
settings.

## Uninstall

Windows Settings → Apps → **fileo** → Uninstall. Folders open in File Explorer again, and the Windows taskbar comes
back if fileo hid it. Your settings stay in `%LOCALAPPDATA%\fileo`.

## Feedback

Found a bug or something odd? [Open an issue](https://github.com/bahrawyX/fileo-releases/issues/new) with:
- your Windows version and fileo version (Windows Settings → Apps → fileo),
- what you did and what you saw (a screenshot helps).

## Privacy

fileo, its sounds helper and the index service make no network requests: no update check, no telemetry, no
account. The index service answers only programs on this PC, over a local named pipe.

The dock goes online only for the widgets that need it:

- **Weather** (on by default) gets the forecast from [Open-Meteo](https://open-meteo.com) for your city's
  coordinates. The city starts as the one in your Windows time zone; you can change it.
- **Calendar** reads only the calendar feeds you add; **LeetCode** and **API counter** (off by default) contact
  only the user name or address you enter.
- **Claude usage** (off by default) sends Claude Code's own sign-in only to api.anthropic.com to show your limits.

Prayer times are worked out on your PC. Clipboard history is kept in memory only, and copies a password manager
marks private are never read.

The dock's design follows [Lucent](https://github.com/Ayoub-Yone/Lucent) by Ayoub-Yone (MIT).
