# Tideguard for Android

A local DNS filter by Mhuradz Alegre (Radz). Android 10 or newer.

## Choose one download

| Installation | Signed APK | Android package |
| --- | --- | --- |
| New installation or update the Radz package | [Tideguard by Radz](https://github.com/mhuradz/Tideguard-updates/releases/download/v1.5.3/Tideguard-Radz-1.5.3.apk) | `com.radz.tideguard` |
| Upgrade the original package and keep its settings | [Compatibility update](https://github.com/mhuradz/Tideguard-updates/releases/download/v1.5.3/Tideguard-1.5.3.apk) | `dev.tideguard.app` |

The two packages run the same features. Android treats them as separate apps. Install just the one you need. Only one VPN can be active in a profile. For an existing installation, open **About → Check for updates** to select the correct package automatically.

Tideguard checks GitHub for app and filter updates when it opens. Select **Update now** to download and verify a new app version or **Later** to dismiss. Android asks before installing. Start protection again after an upgrade.

[Latest release](https://github.com/mhuradz/Tideguard-updates/releases/latest) · [Radz manifest](https://github.com/mhuradz/Tideguard-updates/releases/latest/download/radz.json) · [Compatibility manifest](https://github.com/mhuradz/Tideguard-updates/releases/latest/download/latest.json)

Signing certificate SHA-256 is `e86a6df9a23e084edd8e055e707ca29b45e1832d22645b23ad4d6bd9b2b90d90`.

## Live filters

Ad trace shows only recognized ad domains that received DNS answers. Open a row for details and copy options. Domain matches cannot confirm an ad appeared and may miss unfamiliar providers. On a trusted device the publisher can sign in once in **Filters → Filter admin**. The session persists across restarts until sign-out or loss of access. Use the upload icon beside a domain to publish for one app. The checklist selects rules to upload together. You can upload all visible ad domains at a mark or publish saved Blocklist domains for all apps. Tideguard shows the installed icon, app name and package in **Trace an app**. With **Automatic updates** and **App filters** enabled, Tideguard listens for new matching data from Firebase. Connected phones use published changes on new DNS lookups without reconnecting the VPN. Existing connections and cached results can last longer. Offline devices keep the last saved version. The filter editor is for the publisher only. Regular users need no account.

## Automatic app filters

In version 1.4.1 and later, Tideguard checks the [automatic filter channel](filters/auto/latest.json) on startup and after five minutes away. New revisions download and apply automatically. No device code or approval is required. Open **Filters → Filter updates** to see the installed revision, tap **Check now**, or pause automatic updates. An offline or failed check leaves the last verified filters in place.

The publisher signs each GitHub revision. Matching uses salted codes on the phone. The public files contain no readable app names or domains, although a suspected pair can be tested. No DNS activity or installed app list is uploaded. The original encrypted channel is retained for older versions.

To investigate a missed ad, tap **Trace an app**, pick the app and start filtering. Use **I saw an ad** in the notification to mark the time. Return to **Ad trace** to review the responding hostnames. **Copy filter** puts one package and hostname on the clipboard. Keep traces out of public issues. A hostname may serve legitimate content too. Embedded ads, cached content and connections using a separate DNS resolver can still appear.

## Privacy and support

Tideguard uses Android's VPN slot to filter DNS on your phone. The in-memory session log resets when protection stops. Aggregate totals, settings and custom rules stay on the device. Usage Access is optional. The app checks GitHub on startup and connects to Firebase for live rules. Only the publisher signs in and submits selected filter changes. Checks and downloads send no installed app list, traces, device keys or resource measurements. Support links open only when selected.

[Messenger](https://m.me/mhuradz) · [Telegram @mhuradz](https://t.me/mhuradz)

## Credits

Includes filter data adapted from [AdAway](https://github.com/AdAway/adaway.github.io) by Kicelo, Dominik Schuermann and contributors under [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/), and [Anudeep ND’s Blacklist](https://github.com/anudeepND/blacklist) under the MIT license. Lists are normalized and reduced for local filtering. Manrope is distributed under the SIL Open Font License. Additional notices are available in the app under About.
