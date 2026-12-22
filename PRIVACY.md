# Game Buddies — Privacy Policy

**Effective:** 22 December 2026  
**App:** Game Buddies (`com.dale.gamebuddies`)  
**Publisher:** DalePetzerDev (independent developer)  
**Contact:** [github.com/DalePetzerDev](https://github.com/DalePetzerDev)

Game Buddies is made for children aged 2-8 and their families. It is designed so that playing a game never needs an account, an internet connection, an advert or a purchase.

## The short version

- **No ads. No paywalls. No in-app purchases. No subscriptions.**
- **No accounts, no email addresses, no real names, no photos, no microphone or camera access.**
- **No analytics, no advertising IDs, no trackers, no third-party data-sharing SDKs.**
- Child profiles, progress, Sun Coins, saved looks and settings are stored **only on your device**.
- The app only uses the internet to **check GitHub for a newer version** and, if you choose, to **download that update from GitHub**. That is also the only reason it asks for network, notification or install permission.

## What is stored on your device

All of the following lives in the app's private storage and is never uploaded by Game Buddies:

- Up to four player profiles: an optional name or nickname, chosen play level (2-3, 4-5 or 6-8), optional band lock and an avatar choice.
- Game progress: skills practised, games finished, Sun Coins balance, owned pretend items, wish-list state and saved looks (up to 12).
- Settings: daily play limit, today's play time, volume levels, reduce-motion option and update-notification preference.
- Update metadata: the last time an update check ran, the last version that triggered a notification, and details of a known newer release.

You can see and erase this information in **Grown-ups → Privacy & data → Delete all data**, or delete individual players in **Players & play levels**. Uninstalling the app removes everything. Android cloud backup and device-to-device transfer are disabled for Game Buddies.

## Internet use and app updates

The only network requests Game Buddies makes are to GitHub:

1. **Update check.** About once an hour while the device is online, when you open the app, or when you tap **Check now**, the app requests the latest public release information from `api.github.com/repos/DalePetzerDev/GameBuddies-Releases/releases/latest`. No account information, player details or identifiers are sent by the app. As with any internet request, GitHub can see the connection's IP address and standard request information.
2. **Update download.** If a newer version exists and a grown-up taps **Update**, the app downloads the APK from the public GitHub releases repository (`github.com` / GitHub's release-asset hosts). Before handing it to Android's installer, the app checks the SHA-256 digest supplied by GitHub, the package name, the signing certificate and the version code.

The games themselves make **no network requests** and work fully offline. When the device is offline, update checks simply wait.

You can turn update notifications off in **Grown-ups → App updates**. The app still lets you check manually. GitHub's own privacy practices are described at [github.com/site/privacy](https://github.com/site/privacy).

## Permissions

| Permission | Why it is used |
|---|---|
| `INTERNET` | Check GitHub for a newer release; download the update when a grown-up asks. |
| `ACCESS_NETWORK_STATE` | Let Android's WorkManager run the background update check only when a network is available. |
| `POST_NOTIFICATIONS` | Optional: show one "update available" alert per release version. Requested only from the grown-ups area. |
| `REQUEST_INSTALL_PACKAGES` | Hand a verified update APK to Android's package installer. Android still asks you to confirm every install. |
| `WAKE_LOCK`, `RECEIVE_BOOT_COMPLETED`, `FOREGROUND_SERVICE` | Added by AndroidX WorkManager so the hourly update check can run briefly and be restored after a reboot. They are not used for anything else. |
| `com.dale.gamebuddies.DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION` | An app-internal AndroidX signature permission; it is not granted to other apps. |

Game play itself needs no permissions. In particular, Game Buddies never requests location, camera, microphone, contacts, phone state, external storage or the advertising ID.

## Children's privacy

Game Buddies is directed to children, so it is built to avoid collecting personal information from anyone, including children under 13:

- We do not knowingly collect, use, disclose or sell personal information from children or adults.
- There are no social features, chat, user-generated content sharing, leaderboards, public profiles or external links in the child area.
- Optional notifications are only about app updates, contain no child data, and are requested in the grown-ups area behind a parental gate.
- The grown-ups area is protected by a hold-and-answer parental gate. Parent-facing links (privacy policy, release page) open only from behind that gate.

If you believe we have somehow received personal information through GitHub or another channel, contact us via [github.com/DalePetzerDev](https://github.com/DalePetzerDev) and we will delete what we control.

## Data sharing and sale

We do not sell, rent or share personal information. We have no servers that receive app data.

## Changes

If an update ever adds a feature that needs data collection or a new permission, this policy and the in-app text will be updated first and the change will be described in the release notes. The current version collects nothing.

## Contact

Questions about this policy: [github.com/DalePetzerDev](https://github.com/DalePetzerDev).
