# 4Clarity Downloads

Official installer downloads and release notes for **4Clarity**.

The application source code is private. This public repository contains only
release metadata, downloadable installers, and signed update packages.

## Download 4Clarity 0.4.0

| Platform | Device | Download | Release notes |
| --- | --- | --- | --- |
| Windows | x64 PC (Intel or AMD) | [Windows installer (.exe)](https://github.com/aavo20/4clarity-recorder-releases/releases/download/v0.4.0/4Clarity_0.4.0_x64-setup.exe) | [0.4.0 release notes](https://github.com/aavo20/4clarity-recorder-releases/releases/tag/v0.4.0) |
| macOS | Apple Silicon Mac (M-series) | [Apple Silicon installer (.dmg)](https://github.com/aavo20/4clarity-recorder-releases/releases/download/v0.4.0/4Clarity_0.4.0_aarch64.dmg) | [0.4.0 release notes](https://github.com/aavo20/4clarity-recorder-releases/releases/tag/v0.4.0) |

**Intel Mac:** [Download 4Clarity 0.3.2 (.dmg)](https://github.com/aavo20/4clarity-recorder-releases/releases/download/v0.3.2/4Clarity_0.3.2_x86_64.dmg), the latest release available for Intel Macs.

**Choose one installer for your device.** See
[Choosing a Mac Download](#choosing-a-mac-download) if you're unsure which Mac you have.

The `.app.tar.gz`, `.sig`, and `latest.json` files in the release assets are used
by in-app updates; you do not need to download them manually. The automatically
generated **Source code** archives are not application installers.

All published versions and their release notes are available on the
[Releases page](https://github.com/aavo20/4clarity-recorder-releases/releases).

## What's New in 0.4.0

- **Cloud summaries and titles (beta).** Sign in to generate summaries and
  recording titles in the cloud. Audio stays on your device. You can turn
  cloud processing off in **Settings > Summaries**.
- **Voice recognition (beta).** 4Clarity can identify recurring speakers from
  earlier recordings. Voice data stays on your device and can be cleared.
- **Redesigned workspace.** Customize Overview and browse refreshed Recordings,
  Projects, and Contacts. Settings opens inside the main window.
- **Welcome and synced profiles.** Sign in with Google or an email code, or
  continue as a guest. Accounts sync your name, photo, occupations, and
  alternate names across devices.
- **Automatic summaries and meeting minutes.** New recordings and imported
  audio can get a summary when the transcript is ready. Generate meeting
  minutes as a separate summary.
- **Background offline preparation.** Missing local processing components
  download in the background when the app launches.

See the [full release notes](https://github.com/aavo20/4clarity-recorder-releases/releases/tag/v0.4.0)
for all changes.

## Updating an Existing Installation

**Windows x64 and Apple Silicon:** on official builds from 0.2.5 onward, check
for updates in **Settings > About**. Download 0.4.0, then choose
**Install and restart** when you're ready.

**Upgrading from 0.2.4 or earlier:** download the installer for your device
above and run it to upgrade your existing installation.

**Intel Mac:** stay on 0.3.2. A check for updates may report an error because
the 0.4.0 update feed serves Apple Silicon and Windows x64.

## Choosing a Mac Download

Open **Apple menu > About This Mac** to check your processor:

- If it shows **Chip: Apple M-series**, download the 0.4.0 DMG for Apple Silicon.
- If it shows **Processor: Intel**, download the 0.3.2 DMG for Intel.

Both macOS builds require macOS 14.2 or later.

## Install on Windows

1. Download `4Clarity_0.4.0_x64-setup.exe` from the table above.
2. Open the installer and follow the setup prompts.
3. Launch 4Clarity from the Start menu or desktop shortcut.

The Windows installer does not carry an Authenticode signature. Microsoft Defender
SmartScreen may ask for confirmation. Only continue when the installer was
downloaded from this repository.

## Install on macOS

1. Download the DMG that matches your Mac processor.
2. Open the downloaded DMG.
3. Drag **4Clarity** into **Applications**.
4. Launch 4Clarity from **Applications**.

The macOS application and DMG are signed with the SWEETSOFT D.O.O. Developer ID
and notarized by Apple. End users do not need an Apple Developer account.

Download the DMG directly from GitHub rather than transferring it through a
messaging application. Some sandboxed applications can add quarantine metadata
that prevents an otherwise valid application from opening normally.

## Local Models

Transcription, speaker separation, and summary models are not included in the
installer. Starting in 0.4.0, missing components download in the background
when the app launches. Check progress or retry from **Settings > General**.

Local summaries and automatic recording titles use Qwen3 4B. The summary
component is about **2.5 GB**. Download it before working offline, even if an
older summary model is already installed.

Existing recordings and summaries remain available. Upgrading does not
regenerate saved summaries or delete older model files; unused models can be
removed through Local components when you choose.

## About the Source Code Archives

GitHub automatically adds **Source code (zip)** and **Source code (tar.gz)** to
every tagged release. These archives are snapshots of this public downloads
repository, not the private 4Clarity application source code. They cannot be
removed from the GitHub Releases interface and can be ignored by end users.
