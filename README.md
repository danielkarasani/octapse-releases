# Octapse releases

Public downloads of **Octapse**, a notes, tasks and visual-thinking app for Linux and Android that keeps every note as a plain Markdown file in a folder you choose.

This repository holds **release files and their notes only**. The app's source code is not here. Every file is built and uploaded by the app's own release workflow; nothing here is edited by hand.

## Status

No public release yet. The first one is `v0.1.0`. Until then the [Releases](../../releases) page is empty.

## What each release contains

Open [Releases](../../releases) and pick the newest one that is not marked "Pre-release".

| Platform | File | Notes |
|---|---|---|
| Android, phones and tablets | `.apk` | Signed with the app's release key. The release notes name the oldest Android version it runs on. |
| Fedora and other RPM-based Linux | `.rpm` | |
| Debian, Ubuntu and other DEB-based Linux | `.deb` | |
| Any other Linux | `.AppImage` | One file, no installation. |
| Every file | `SHA256SUMS` | The checksum of each file, to check that a download is complete and unchanged. |

Windows follows later. macOS, iPhone and iPad are planned, with no date yet.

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

## Check a download

Put `SHA256SUMS` in the same folder as the files you downloaded, then run:

```bash
sha256sum --check --ignore-missing SHA256SUMS
```

Each file you downloaded must say `OK`. If one says `FAILED`, delete it and download it again.

## Problems, ideas and questions

- **A bug or an idea:** open an [issue](../../issues/new/choose) and pick the form that fits: *Bug report*, *Idea* or *Folder idea*. The form asks for the version, device and system.
- **Without a GitHub account, or a question:** use the [support page](https://octapse-site.octapse.workers.dev/support) of the Octapse website.

Issues are public: never paste private notes, passwords or personal data.

## What Octapse never does

No account, no analytics, no ads, no crash reports. Your notes stay plain files on your device and work offline.
