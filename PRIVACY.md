# Exterminatus — Privacy Policy

**Version:** 1.0  
**Last updated:** 28 December 2026  
**Scope:** Official Exterminatus Stable and Dev builds, including Build 1.4.2, and project feedback submitted on GitHub.  
**Project maintainer:** neko no hitai (GitHub: [@nekonohitai](https://github.com/nekonohitai))

[Русская версия](PRIVACY.ru.md)

## 1. Overview

Exterminatus is a local Android utility that uses Shizuku-Next to manage and stop selected applications. The application does not require an Exterminatus account. The current implementation has no dedicated project backend, advertising system, analytics SDK or automatic crash-reporting service.

The project does not automatically upload your installed-app list, process information, preferences or backup files to the maintainer. The internet is used for the built-in GitHub update feature. GitHub processes network requests under its own privacy terms, as explained below.

## 2. Data processed on your device

| Information | Purpose and location |
| --- | --- |
| Installed applications, package names, display names, icons and system-app status | Identify apps available for selection. Read locally from Android. |
| Running process information and elapsed running time | Show process timers and verify whether selected apps have stopped. Obtained locally through Shizuku. |
| Selected package names, sorting, appearance, settings, release-note display state and widget state | Preserve your configuration and provide app functionality. Stored in the app's private local storage. |
| Shizuku-Next Intent authorization key | Authorize local interaction with Shizuku-Next. Stored encrypted using AES-GCM with a key managed by Android Keystore. Decrypted when needed and supplied to Shizuku-Next locally. |
| GitHub access token (Dev channel only) | Access the private Dev update repository. Stored encrypted using Android Keystore and sent to GitHub's API over HTTPS as described in section 3. |
| Temporary update files and widget error messages | Prepare and verify updates and display local status or error information. Stored locally. |

The app does not request Android permissions to read contacts, messages, call logs, photos, microphone or camera, or to obtain precise device location. An export or import accesses the specific document selected through Android's file picker.

Temporary images of the app's own interface may be created in memory to produce smooth visual transitions. They are not saved as screenshots or uploaded.

## 3. GitHub updates and external services

Exterminatus checks for and downloads releases through GitHub when you initiate an update check or allow automatic update checking in settings. Downloads may be delivered through GitHub's release file servers.

- Stable updates use public release information. A GitHub account or token is not required.
- Dev updates use the access token supplied by the user. It is sent in an authorization header to the GitHub API over HTTPS, and is not forwarded to release download servers when the request redirects away from that API.
- Requests include standard network information, such as the IP address observed by the service, request time and a user-agent identifying Exterminatus. The Dev token may allow GitHub to associate authenticated requests with an account.
- The application verifies downloaded APKs locally before handing them to Android's package installer.

GitHub may collect and retain technical or account information according to its own policies and may process it internationally. Exterminatus does not control GitHub's infrastructure or retention periods.

[GitHub General Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement)

You can disable automatic checking and downloading in the app's update settings. Manual checks and downloads will still connect to GitHub when requested. Shizuku-Next, Android and the chosen file-storage provider are independent software or services; their own privacy terms and device settings may apply.

## 4. Android permissions

| Permission or capability | Why it is used |
| --- | --- |
| QUERY_ALL_PACKAGES | Discover installed applications so the app list can be created and filtered. |
| INTERNET | Retrieve release information and download updates. |
| ACCESS_NETWORK_STATE | Determine network availability and whether automatic downloads should run over Wi-Fi. |
| REQUEST_INSTALL_PACKAGES | Open Android's package installer when an update is ready. Android handles installation authorization. |
| FOREGROUND_SERVICE | Support the short-lived widget operation that stops selected apps. |
| POST_NOTIFICATIONS | Display update and operation status notifications, and report errors if permitted. |
| Shizuku API access | Read local process information and request supported Android operations such as force-stopping selected apps. |

Android permissions can be managed in the system settings. Shizuku access can be revoked in Shizuku-Next. Removing access may disable the relevant functionality.

## 5. Backup, retention and deletion

Most saved app data remains on the device until it is changed, removed, cleared or the application is uninstalled. Temporary process data is refreshed during operation. Installed update files are cleaned up by the application during subsequent launches when applicable.

The user-initiated export creates a readable JSON file containing selected package names, sorting and supported settings, and excludes Intent keys, GitHub tokens and downloaded update files. Anyone who can access this document may be able to read its contents. If you choose a cloud-backed location, the file may be stored or synchronized by that provider.

You can remove selected apps from your list, adjust settings, remove the Dev access token in Dev update settings, or clear Exterminatus's app data in Android settings. Clearing data or fully uninstalling the app normally removes its private local data. Exported files and records held by other services are not automatically deleted. Revoke GitHub tokens on GitHub if they are no longer needed.

Android automatic application backup is disabled in the app manifest. Device migration behavior may nevertheless vary by Android version and manufacturer.

## 6. Feedback and privacy requests

If you voluntarily open a GitHub issue or send feedback, the maintainer may receive the information you provide, such as your GitHub username, device model, version, description of the problem, logs or screenshots. This information is used to investigate or respond to requests, not for advertising or profiling.

GitHub issues are generally public. Do not post authorization keys, access tokens, personal information or unredacted logs. Issue content may remain available in project history or under GitHub's retention rules.

Where applicable, you may exercise your privacy rights, including requesting access, correction or deletion of feedback data under the maintainer's control. Contact the maintainer via the [project repository](https://github.com/nekonohitai/Exterminatus) for non-sensitive enquiries or use a private contact method listed on the maintainer's GitHub profile if available. Do not include personal data in a public issue; ask for a private way to communicate first.

Requests about data processed by GitHub itself should also be directed to GitHub using its privacy statement. The maintainer does not receive your on-device app data and cannot directly access or delete it remotely.

## 7. Changes to this policy

This notice may be updated when the application, permissions or external services change. The revised version and date will be published in the official public repository.

Official repository: <https://github.com/nekonohitai/Exterminatus>
