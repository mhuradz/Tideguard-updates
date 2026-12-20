# Tideguard for Android

A local DNS filter by Mhuradz Alegre (Radz). Android 10 or newer.

## Choose one download

| Installation | Signed APK | Android package |
| --- | --- | --- |
| New installation | [Tideguard by Radz](https://github.com/mhuradz/Tideguard-updates/releases/download/v1.4.0/Tideguard-Radz-1.4.0.apk) | `com.radz.tideguard` |
| Update a previous Tideguard installation and keep its settings | [Compatibility update](https://github.com/mhuradz/Tideguard-updates/releases/download/v1.4.0/Tideguard-1.4.0.apk) | `dev.tideguard.app` |

The two packages run the same features. Android treats them as separate apps. Install just the one you need. Only one VPN can be active in a profile. Version 1.3 users can get the compatibility update through **About → Check for updates**.

Tideguard checks GitHub for app and filter updates when it opens. Select **Update now** to download and verify a new app version or **Later** to dismiss. Android asks before installing. Start protection again after an upgrade.

[Latest release](https://github.com/mhuradz/Tideguard-updates/releases/latest) · [Radz manifest](https://github.com/mhuradz/Tideguard-updates/releases/latest/download/radz.json) · [Compatibility manifest](https://github.com/mhuradz/Tideguard-updates/releases/latest/download/latest.json)

Signing certificate SHA-256 is `e86a6df9a23e084edd8e055e707ca29b45e1832d22645b23ad4d6bd9b2b90d90`.

## Encrypted app filters

Bundled lists work immediately. To use the [encrypted filter channel](filters/latest.json), open **Filters → Filter updates → Copy device code**. Share the public code privately with the publisher once for approval. Then choose **Check for filters → Download & apply**. The signed revision takes effect on new DNS requests. Clearing data or reinstalling may require another approval. The publisher retains the public keys of approved installations for future revisions.

To investigate a missed ad, tap **Trace an app**, pick the app and start filtering. Use **I saw an ad** in the notification to mark the time. Return to **Ad trace** to review the responding hostnames. **Copy filter** puts one package and hostname on the clipboard. Keep traces and device codes out of public issues. A hostname may serve legitimate content too. Embedded ads, cached content and connections using a separate DNS resolver can still appear.

## Privacy and support

Tideguard uses Android's VPN slot to filter DNS on your phone. The in-memory session log resets when protection stops. Aggregate totals, settings and custom rules stay on the device. Usage Access is optional. The app checks public GitHub metadata on startup. Checks and downloads send no installed app list, traces, device keys or resource measurements. Support links open only when selected.

[Messenger](https://m.me/mhuradz) · [Telegram @mhuradz](https://t.me/mhuradz)

## Credits

Includes filter data adapted from [AdAway](https://github.com/AdAway/adaway.github.io) by Kicelo, Dominik Schuermann and contributors under [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/), and [Anudeep ND’s Blacklist](https://github.com/anudeepND/blacklist) under the MIT license. Lists are normalized and reduced for local filtering. Manrope is distributed under the SIL Open Font License. Additional notices are available in the app under About.
