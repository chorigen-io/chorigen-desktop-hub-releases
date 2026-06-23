# Chorigen Desktop Hub — Downloads

Public installers and the auto-update feed for the **Chorigen Desktop Hub**.
This repository contains **release binaries only** — the application source is
maintained privately.

## Download

Grab the latest installer for your operating system from the
**[latest release »](https://github.com/chorigen-io/chorigen-desktop-hub-releases/releases/latest)**:

| OS | File |
|----|------|
| Windows | `chorigen-desktop-hub-<version>-setup.exe` |
| macOS | `chorigen-desktop-hub-<version>.dmg` |
| Linux | `chorigen-desktop-hub-<version>.AppImage` or `.deb` |

## Install notes (feedback builds are unsigned)

You may see an operating-system trust prompt — this is expected during the
feedback phase:

- **Windows** — SmartScreen → **More info → Run anyway**.
- **macOS** — Gatekeeper → **System Settings → Privacy & Security → Open Anyway**.
- **Linux** — make the AppImage executable (`chmod +x`) and run it.

## Updates

The app checks for updates at launch and periodically. When a newer version is
available it shows a notice — choose **Update now** (it downloads, verifies, and
relaunches; your data is kept) or **Later**.

> **macOS:** in-app auto-update requires code signing, which is not yet enabled.
> To update on macOS, download the latest `.dmg` and reinstall.

## Roll back

Previous builds remain available here for ~7 days. To revert, download an older
release's installer and reinstall.

## Feedback

Found a bug or have a suggestion? **[Open an issue »](https://github.com/chorigen-io/chorigen-desktop-hub-releases/issues)**

---

Verifying a download: each release includes `latest.yml` (and `latest-mac.yml` /
`latest-linux.yml`) listing the SHA-512 checksum the app uses to verify updates.
