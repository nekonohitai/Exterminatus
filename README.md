<div align="center">

# Exterminatus

> **⚠️ Important**
>
> Public downloads are temporarily suspended pending intellectual property permissions.
>
> Development remains active.

**Manage and stop selected Android apps with Shizuku-Next — no root required.**

![Platform](https://img.shields.io/badge/Android-11%2B-3DDC84?logo=android&logoColor=white)
![Root](https://img.shields.io/badge/Root-not_required-555555)
![Distribution](https://img.shields.io/badge/Distribution-Freeware-555555)

**English** · [Русский](README.ru.md)

[Releases](https://github.com/nekonohitai/Exterminatus/releases) · [Report a bug](https://github.com/nekonohitai/Exterminatus/issues/new) · [Request a feature](https://github.com/nekonohitai/Exterminatus/issues/new)

</div>

---

## About

Exterminatus is an Android utility for force-stopping selected applications through Shizuku-Next. Create your own list of apps and stop individual targets or the entire list with a single action. The app is designed for manual control of background activity without rooting your device.

## Features

- **Custom app list** — add and remove applications, search, filter user-installed and system apps, and sort the list.
- **Selective and bulk stopping** — force-stop selected apps or every app in your list.
- **Process timers** — see how long detected app processes have been running; this is not screen-time or battery-consumption tracking.
- **Home screen widget** — stop all apps on your list without navigating through the main interface.
- **Appearance** — system, light, dark and AMOLED themes, with configurable animations.
- **Built-in updates** — check, download and install stable releases through GitHub, with Android's installation confirmation.
- **Backup and restore** — export and import the app list and supported settings.
- **Changelog and patch notes** — view release history and see what changed after a new build.

## Requirements

| Requirement | Details |
| --- | --- |
| Android | 11 (API 30) or newer |
| Root | Not required |
| Shizuku | Shizuku-Next with working Intent authorization and API access |
| Internet | Needed to check for and download releases |
| GitHub account | Not required for Stable updates |

Device compatibility depends on the Android version, manufacturer firmware and the permissions available to Shizuku-Next. The minimum Android version describes the app's installation requirement; it is not a guarantee of compatibility with every device.

## Installation

1. Install and configure Shizuku-Next. Start its service using the supported method on your device.
2. Obtain the signed Stable APK from this repository's [Releases](https://github.com/nekonohitai/Exterminatus/releases).
3. Install the APK using Android's package installer. Grant installation permission to the installer source only if required.
4. Open Exterminatus. Enter the Intent authorization key from your own Shizuku-Next installation when prompted and grant API access.
5. Add the apps you want to manage, then use the stop-all or stop-selected action.

> Keep your Intent key private. Never share it in issues, screenshots or bug reports.

## Updates and backups

The Stable channel does not require a GitHub token. You can check for new builds in the app's update settings and install them through Android's package installer.

Install updates over the existing app to preserve your settings. Do not uninstall the current version during a normal update. Use the in-app export feature before clearing data or moving to another device. The export does not include Intent keys or GitHub tokens.

## Important notes

- Force-stopping an app can interrupt ongoing tasks, background activity, alarms and notifications until the app is restarted. Be especially careful when selecting system apps.
- After a device reboot, Shizuku-Next may require manual setup or restart. Some manufacturer-specific restrictions can affect its operation.
- Exterminatus is not a RAM cleaner or a battery-consumption meter; it does not promise battery-life or performance improvements.

## Feedback

Found a bug or have a suggestion? Open an [issue](https://github.com/nekonohitai/Exterminatus/issues).

For bug reports, please include:

- Device model and Android version
- Exterminatus build and Shizuku-Next version
- Steps to reproduce the issue
- Expected and actual behavior
- Relevant screenshots or logs, with credentials and personal data removed

## Project and licensing

Exterminatus is a free-to-use, closed-source project. This public repository is the project's release, documentation and feedback hub. It is not a publication of the application's source code.

The application incorporates third-party components, including Shizuku API, AndroidX and fonts. These components remain subject to their respective licenses. Exterminatus is an independent project and is not affiliated with or endorsed by their authors.

Copyright © 2026 neko no hitai. All rights reserved over original project materials, except where otherwise stated.

---

<div align="center">

Powered by **neko no hitai**

</div>
