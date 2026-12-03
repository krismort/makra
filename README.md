# Makra

The little robot that lives in your computer and gets things done.

This repository holds **Makra's releases**: the installers of the desktop app, and the small
files that tell an installed Makra what the current version is. There is no source code here.

## Get Makra

- **Website:** https://makra.ai
- **Latest release:** https://github.com/krismort/makra/releases/latest

Makra is a Mac app for now. Pick the file for your Mac:

| Your Mac | File |
|---|---|
| Apple silicon (M1 and newer) | `Makra-<version>-mac-arm64.dmg` |
| Intel | `Makra-<version>-mac-x64.dmg` |

Open the file and drag Makra to Applications.

## What is in here

| Where | What |
|---|---|
| [Releases](https://github.com/krismort/makra/releases) | One release per version (`v0.1.14`, …) with the installers (`.dmg`), the archives the updater downloads (`.zip`) and their block maps. |
| `feed/latest-mac.yml` | What an installed Makra reads to see whether there is a newer version. |
| `feed/manifest.json` | The same, for the download page: every platform's current files and sizes. |

Everything here is written by Makra's release step. Nothing is edited by hand.
