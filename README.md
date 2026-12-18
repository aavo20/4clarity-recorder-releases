# 4Clarity Downloads

Official installer downloads and release notes for **4Clarity**.

The application source code is private. This public repository contains only
release metadata, downloadable installers, and signed update packages.

## Download 4Clarity 0.5.0

| Platform | Device | Download | Release notes |
| --- | --- | --- | --- |
| Windows | x64 PC (Intel or AMD) | [Windows installer (.exe)](https://github.com/aavo20/4clarity-recorder-releases/releases/download/v0.5.0/4Clarity_0.5.0_x64-setup.exe) | [0.5.0 release notes](https://github.com/aavo20/4clarity-recorder-releases/releases/tag/v0.5.0) |
| macOS | Apple Silicon Mac (M-series) | [Apple Silicon installer (.dmg)](https://github.com/aavo20/4clarity-recorder-releases/releases/download/v0.5.0/4Clarity_0.5.0_aarch64.dmg) | [0.5.0 release notes](https://github.com/aavo20/4clarity-recorder-releases/releases/tag/v0.5.0) |

**Intel Mac:** [Download 4Clarity 0.3.2 (.dmg)](https://github.com/aavo20/4clarity-recorder-releases/releases/download/v0.3.2/4Clarity_0.3.2_x86_64.dmg), the latest release available for Intel Macs.

**Choose one installer for your device.** See
[Choosing a Mac Download](#choosing-a-mac-download) if you're unsure which Mac you have.

The `.app.tar.gz`, `.sig`, and `latest.json` files in the release assets are used
by in-app updates; you do not need to download them manually. The automatically
generated **Source code** archives are not application installers.

All published versions and their release notes are available on the
[Releases page](https://github.com/aavo20/4clarity-recorder-releases/releases).

## What's New in 0.5.0

- **Tasks (beta).** A Tasks page with Inbox, Today, Upcoming, No date, and Done
  lists. Type a task in one line and 4Clarity reads its owner, date, priority,
  and project. Switch a list to a board or change several tasks at once.
- **Tasks found in your recordings (beta).** After a cloud summary, 4Clarity
  lists what people agreed to do. Review them in the recording's Tasks tab or
  in Inbox, and add the ones you want.
- **Ask 4Clarity (beta).** Ask about a recording and get answers that link to
  the moments they quote. With cloud processing, ask across all your
  recordings.
- **Search what recordings say.** The top-bar search looks through
  transcripts, summaries, people, tags, and projects.
- **A clearer sidebar.** Home and Tasks sit at the top, pinned recordings stay
  at the top of Recordings, and each section folds.
- **A live transcript that shows what is happening.** See who is talking and
  how far behind the text is, and get a warning when the microphone sends only
  silence.
- **No Keychain prompt after updating on macOS.** Your account comes back
  without a password dialog.

See the [full release notes](https://github.com/aavo20/4clarity-recorder-releases/releases/tag/v0.5.0)
for all changes.

## Updating an Existing Installation

**Windows x64 and Apple Silicon:** on official builds from 0.2.5 onward, check
for updates in **Settings > About**. Download 0.5.0, then choose
**Install and restart** when you're ready.

**Upgrading from 0.2.4 or earlier:** download the installer for your device
above and run it to upgrade your existing installation.

**Intel Mac:** stay on 0.3.2. A check for updates may report an error because
the 0.5.0 update feed serves Apple Silicon and Windows x64.

## Choosing a Mac Download

Open **Apple menu > About This Mac** to check your processor:

- If it shows **Chip: Apple M-series**, download the 0.5.0 DMG for Apple Silicon.
- If it shows **Processor: Intel**, download the 0.3.2 DMG for Intel.

Both macOS builds require macOS 14.2 or later.

## Install on Windows

1. Download `4Clarity_0.5.0_x64-setup.exe` from the table above.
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

0.5.0 uses a new local speaker-separation engine. Its components download in
the background on the first launch after updating; existing transcripts stay as
they are.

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
