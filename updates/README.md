# MOROKA STUDIO — Android update manifest

Public manifest:
https://moroka-studio.github.io/updates/manifest.json

The manifest is shared by AEROX AI and AutoDiler Simulator.
Each app must compare its installed versionCode with the matching entry in `apps`.

## Release asset names

- AEROX AI: `AEROX-AI.apk`
- AutoDiler Simulator: `AutoDiler-Simulator.apk`

Do not publish placeholder or unsigned APKs. Releases must use the same applicationId and signing key as the installed app.

Android requires the user to confirm APK installation. This updater cannot silently install an ordinary app update.
