# Game Buddies — Releases

Installable APKs for **Game Buddies**, a free offline play suite for children aged **2-8**: 20 little games across six worlds, with no ads, no paywall and no in-app purchases.

> **This repository contains release binaries and install notes only. No source code lives here.** The source is maintained in a private repository.

## Download

- **Latest release:** [github.com/DalePetzerDev/GameBuddies-Releases/releases/latest](https://github.com/DalePetzerDev/GameBuddies-Releases/releases/latest)
- **All releases:** [github.com/DalePetzerDev/GameBuddies-Releases/releases](https://github.com/DalePetzerDev/GameBuddies-Releases/releases)
- **Privacy policy:** [PRIVACY.md](PRIVACY.md)

## Current build — v1.0.0

| | |
| --- | --- |
| File | `GameBuddies-1.0.0.apk` |
| Size | 2.88 MB (3,017,709 bytes) |
| SHA-256 | `C9891CFA03A7D722C52FEE8DDFABD761D8EBDEA4C6DEF8C8FCA78A6E9E3998D8` |
| Package | `com.dale.gamebuddies` |
| Version | 1.0.0 (versionCode 1) |
| Android | 6.0+ (minSdk 23, targetSdk 36) |
| Build type | Release-signed, R8-optimized, no native libraries |
| Signing certificate SHA-256 | `a6a6014f07b4fe61e7691cdcbf5cd6ec68e28442d918d8cf49369f7596291842` |

### Install

**On a phone or tablet**

1. Open the [latest release page](https://github.com/DalePetzerDev/GameBuddies-Releases/releases/latest) on your Android device.
2. Download `GameBuddies-1.0.0.apk` (or the latest version offered).
3. Allow installation from that source when Android asks, then open **Game Buddies**.
4. Tap **Grown-ups: set up**, pass the parental gate, add a child and choose a play level. You can allow update notifications during setup.

**With adb**

```powershell
adb install -r GameBuddies-1.0.0.apk
```

Verify the download:

```powershell
Get-FileHash .\GameBuddies-1.0.0.apk -Algorithm SHA256
```

The hash should match the SHA-256 above.

**A note about sideloading:** Game Buddies is self-signed and not distributed through Google Play. Android may show a "Play Protect" or "unknown app" warning the first time you install it or an update. Only install the APK if its SHA-256 matches the value above. The in-app updater opens Android's own installer for each update, so Android will always ask you to confirm.

## What's inside

- **Three play levels in one app:** Tots 2-3 (big buttons, tap only, no reading), Preschool 4-5 (counting to 10, simple dragging) and Big Kids 6-8 (reading, play money, planning). Switch levels with one tap on the home screen; a grown-up can lock the pill.
- **20 playable activities:**
  - **Sparkle Studio:** Unicorn Dress-Up (pick a friend, hair, outfits and colours, glitter and face paint, Boutique with pretend Sun Coins, Stage and Lookbook) and Unicorn Care.
  - **Number Nook:** Snack Cafe, Counting Critters, Shape Bakery, Pattern Parade, Market Day.
  - **Letter Lagoon:** Sound Safari, Trace & Race, Story Builder.
  - **Curious Lab:** Sink or Float, Bridge Builder, Color Mix Lab.
  - **Cozy Corner:** Pet Clinic, Feelings Friends, Brush & Bedtime.
  - **Make & Move:** Color Splash, Beat Makers, Puzzle Pals, Memory Garden.
- **Grown-ups area behind a parental gate:** up to four child profiles, play levels and optional band lock, optional daily time limit (off by default), voice/music/SFX volume, reduce-motion, plain-language progress, "Try this offline" ideas, privacy text, delete-all-data, and app updates.
- **Offline play:** every game, sticker, song, sound effect and core voice prompt is bundled. No internet is needed to play, and there are no ads, analytics, accounts or purchases.
- **Inclusive by design:** girls and boys (and grown-up friends) can wear every outfit; skin tones, hair textures, a hijab, glasses, a hearing aid and a wheelchair are free, always-visible options, never shop items or random rewards.

## In-app updates + update notifications

Game Buddies keeps itself up to date from this public repository:

- **When it checks:** when the app opens (at most every 6 hours), from **Grown-ups → App updates → Check now**, and in the background about **once an hour while the device is online** through Android WorkManager. Background checks are skipped when offline.
- **Update notification:** when a newer release is found, the app posts **one alert per release version** on its "App updates" channel: *"Grown-ups: Game Buddies vX.Y.Z is available"*. It never alerts for the version already installed, never repeats the same version, and never sends marketing or child-facing notifications. Android may delay background work for battery optimisation (Doze); opening the app or tapping **Check now** checks straight away.
- **Update now:** from the grown-ups area (or by tapping the notification and passing the parental gate), **Update to vX.Y.Z** downloads the APK from this repository, verifies GitHub's SHA-256 digest plus the package name, signing key and a higher version code, then hands it to Android's installer. Android asks you to confirm. Profiles, progress, Sun Coins, saved looks and settings are preserved.
- **Notification permission:** Android 13+ asks for notification permission so the update alert can appear. If you decline, updates still work from the grown-ups area; you can enable alerts later in the app or in Android settings.
- **Install permission:** Android asks once to allow "Install unknown apps" for Game Buddies when you choose **Update now**. The app opens that setting for you and starts the download when you return.

**How to publish a future release (maintainer):** bump the version, build the signed release APK with the same key, and publish a GitHub release on this repository with the APK named `GameBuddies-<version>.apk`. Existing installs pick it up automatically on the next check. The source repository contains `tools/ship.py` to do this in one step.

## Permissions

| Permission | Why |
|---|---|
| Internet | Check GitHub for a newer version and download the update you ask for. |
| Network state | Let the hourly update check wait until a network is available. |
| Notifications | Optional: the single "update available" alert per release. |
| Install unknown apps | Hand a downloaded, verified update to Android's installer. |
| Wake lock, receive boot completed, foreground service | Added by AndroidX WorkManager so the hourly update check can run briefly and be restored after a reboot. |

Game play requires no permissions. Game Buddies does not request location, camera, microphone, contacts, phone state or storage. See [PRIVACY.md](PRIVACY.md) for the full privacy policy.

## Credits

Sticker artwork by [OpenMoji](https://openmoji.org) (CC BY-SA 4.0). Voice prompts generated with Windows SAPI; dynamic phrases use the device's on-device English TextToSpeech voice. Music and sound effects are original synthesised tones. No third-party advertising, analytics or tracking libraries are included.

## Requirements and limitations

- Android 6.0+ (API 23+), built and targeted for API 36. No native libraries; one APK works on 32- and 64-bit devices.
- Update checks need an internet connection; game play does not.
- On Android 6-7, some dynamic spoken phrases depend on an English TextToSpeech engine; bundled core prompts and all visual instructions still work offline.
- Background update checks are periodic (about hourly when online), not instant server push. Android's battery optimisation can delay them; opening the app checks immediately (throttled to once every 6 hours unless you tap **Check now**).
- The in-app update install uses Android's package installer, which may show Play Protect warnings for any app installed outside Google Play. Confirm the SHA-256 of downloaded releases if in doubt.
