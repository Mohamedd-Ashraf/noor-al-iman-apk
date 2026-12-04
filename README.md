# Noor Al-Iman — test APKs

Public **test** builds of [Noor Al-Iman](https://github.com/Mohamedd-Ashraf/Noor-Al-Imaan).

These are **not** Play Store releases. Debug builds are unsigned-for-store (debug-signed). Prod/signed builds are for tester sideload only.

## Latest downloads

Bookmark these links. Each CI upload overwrites the file in place.

| Build | Download |
|-------|----------|
| Debug arm64 (phones) | [app-debug-arm64-latest.apk](https://github.com/Mohamedd-Ashraf/noor-al-iman-apk/releases/download/apk-latest/app-debug-arm64-latest.apk) |
| Debug x64 (emulators) | [app-debug-x64-latest.apk](https://github.com/Mohamedd-Ashraf/noor-al-iman-apk/releases/download/apk-latest/app-debug-x64-latest.apk) |
| Prod/signed arm64 (phones) | [app-prod-arm64-latest.apk](https://github.com/Mohamedd-Ashraf/noor-al-iman-apk/releases/download/apk-latest/app-prod-arm64-latest.apk) |
| Prod/signed x64 (emulators) | [app-prod-x64-latest.apk](https://github.com/Mohamedd-Ashraf/noor-al-iman-apk/releases/download/apk-latest/app-prod-x64-latest.apk) |

Tag: `apk-latest`

## Notes

- Use **x64** on desktop emulators; **arm64** on phones and BrowserStack devices.
- Versioned copies (`app-debug-arm64-1.5.2_2102.apk`) may also appear on the same tag; prefer the `-latest` files.
- Source workflow: `Upload latest APK` in the private app repository.
