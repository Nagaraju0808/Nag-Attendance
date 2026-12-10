# Android app

A Trusted Web Activity that opens https://nag-attendance.vercel.app full screen as a normal Android app
(own icon, own task, no browser bar). Updates to the website show up in the app straight away; the APK
only needs rebuilding to change the icon, name, colours or package settings.

The built APK is published at `/nag-attendance.apk` on the site (see the "Android app" card in Settings).

## Build

Needs JDK 17+, Gradle 8.9+ and the Android SDK (platform 35, build-tools 35).

1. Put the release keystore somewhere safe and create `android/keystore.properties` (never commit it):

   ```
   storeFile=/absolute/path/to/nag-attendance-release.jks
   storePassword=...
   keyAlias=nagattendance
   keyPassword=...
   ```

2. Bump `versionCode` (and `versionName`) in `app/build.gradle`.
3. `cd android && gradle assembleRelease`
4. Copy `app/build/outputs/apk/release/app-release.apk` to `../nag-attendance.apk` and deploy.

Always sign with the same keystore: Android refuses to update an installed app signed with a different
key, and `/.well-known/assetlinks.json` lists this key's SHA-256 fingerprint
(`45:E1:DF:D5:...:FC:30:8A`). If the key changes, add the new fingerprint there or the app shows a
browser bar.
