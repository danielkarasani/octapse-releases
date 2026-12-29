# Octapse releases

Public downloads of **Octapse**, a notes, tasks and visual-thinking app for Android, Linux, Windows and Mac that keeps every note as a plain Markdown file in a folder you choose.

This repository holds **release files and their notes only**. The app's source code is not here. Every file is built by the app's own release workflow and copied here unchanged; `SHA256SUMS` comes from that build.

## Status

The first public release is `v0.1.1`. It was checked on build machines and an Android emulator, not yet on real devices; its notes say what is known. Keep a copy of your notes elsewhere, as with every new app.

## What each release contains

Open [Releases](../../releases) and pick the newest one that is not marked "Pre-release".

| Platform | File | Notes |
|---|---|---|
| Android, phones and tablets | `.apk` | Signed with the app's release key. The release notes name the oldest Android version it runs on. |
| Fedora and other RPM-based Linux | `.rpm` | |
| Debian, Ubuntu and other DEB-based Linux | `.deb` | |
| Any other Linux | `.AppImage` | One file, no installation. |
| Windows 10 and 11 | `-setup.exe` | Not signed, so Windows SmartScreen warns at the first start. |
| macOS 13.3 or later, Apple silicon and Intel | `.dmg` | Not registered with Apple, so macOS blocks the first start; see below. |
| The parts lists | `-parts-*.cdx.json` | The Rust crates and npm packages in each build, with versions. |
| Every file | `SHA256SUMS` | The checksum of each file, to check that a download is complete and unchanged. |

iPhone and iPad are planned, with no date yet.

## Install

**Fedora:** in a terminal, in the folder with the download:

```bash
sudo dnf install ./Octapse-*.x86_64.rpm
```

**Debian or Ubuntu:**

```bash
sudo apt install ./Octapse_*_amd64.deb
```

**AppImage:** make it runnable, then start it:

```bash
chmod +x Octapse_*_amd64.AppImage && ./Octapse_*_amd64.AppImage
```

**Android:** open the `.apk` on the phone or tablet. Android asks once whether the app you opened it with (for example the browser or the file manager) may install apps; allow it, then install. On first start, Octapse asks which folder holds your notes.

**Windows:** run the `-setup.exe`. SmartScreen warns, because the installer is not signed: click "More info", then "Run anyway".

**Mac:** open the `.dmg` and drag Octapse into Applications. macOS blocks the first start, because the app is not registered with Apple: open Octapse once, close the message, then open System Settings → Privacy & Security, scroll down, click "Open Anyway" and confirm. After an update macOS may ask this again.

## Check a download

Put `SHA256SUMS` in the same folder as the files you downloaded, then run:

```bash
sha256sum --check --ignore-missing SHA256SUMS
```

On a Mac: `shasum -a 256 --check --ignore-missing SHA256SUMS`. On Windows, compare the answer of `Get-FileHash <file>` in PowerShell with the file's line.

Each file you downloaded must say `OK`. If one says `FAILED`, delete it and download it again.

## Problems, ideas and questions

- **A bug or an idea:** open an [issue](../../issues/new/choose) and pick the form that fits: *Bug report*, *Idea* or *Folder idea*. The form asks for the version, device and system.
- **Without a GitHub account, or a question:** use the [support page](https://octapse-site.octapse.workers.dev/support) of the Octapse website.

Issues are public: never paste private notes, passwords or personal data.

## What Octapse never does

No account, no analytics, no ads, no crash reports. Your notes stay plain files on your device and work offline.
