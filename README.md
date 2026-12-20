# Tideguard updates

[Download the latest Android release](https://github.com/mhuradz/Tideguard-updates/releases/latest)

Tideguard is a local DNS filter for Android 10 and newer, developed by Radz. The app can filter DNS for one app or all apps. Ads delivered inside media, through a shared service, or through a separate resolver may still appear.

## Install and update

Download the APK from Releases. Install it over the existing Tideguard app to keep your settings. On version 1.3 and later, tap the information icon and choose **Check for updates**. After a verified download, Android asks for confirmation before installing. Restart protection after an update.

Each release includes a signed APK and a [version file](https://github.com/mhuradz/Tideguard-updates/releases/latest/download/latest.json) with its size and SHA-256 digest.

- Android package `dev.tideguard.app`
- Signing certificate SHA-256 `e86a6df9a23e084edd8e055e707ca29b45e1832d22645b23ad4d6bd9b2b90d90`

## Privacy

Tideguard uses the Android VPN slot to filter DNS locally. It keeps a session log in memory until filtering stops. Aggregate totals, settings and custom rules stay on the device. Usage Access is optional and adds recent activity and service information to the Running apps screen. Update checks and downloads contact GitHub. They do not send your app list, DNS history or device readings.

## Credits

Includes filter data adapted from [AdAway](https://github.com/AdAway/adaway.github.io) by Kicelo, Dominik Schuermann and contributors under [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/), and [Anudeep ND’s Blacklist](https://github.com/anudeepND/blacklist) under the MIT license. Lists are normalized and reduced for local filtering. Manrope is distributed under the SIL Open Font License. Additional notices are available in the app under About.
