# Ahli Sonar releases

Download artifacts for **Ahli Sonar**, the offline-mesh messenger for
Al-Ahli fans. Source code lives in the private repository
[`koora-apps/ahli-sonar-mobile`](https://github.com/koora-apps/ahli-sonar-mobile).

## Current release — v0.1-alpha.1 (signed alpha)

| File | Purpose |
|------|---------|
| [`ahli-v0.1-alpha.1.apk`](https://github.com/koora-apps/ahli-sonar-releases/releases/download/v0.1-alpha.1/ahli-v0.1-alpha.1.apk) | Signed Android APK, version code 1 |
| `ahli-v0.1-alpha.1.apk.sha256` | SHA-256 checksum of the APK above |

- Package: `fans.ahli.sonar`
- Version: `0.1-alpha.1` (versionCode 1), minSdk 26, targetSdk 35
- APK SHA-256: `304569717e87fbe4ce59f9d5d84685d249629ef0edb6a0501cef45855b0eff62`
- Signing certificate SHA-256: `4E8AE5BC9785E323EFB2600FA83BE4530838D9B5FF264A5EA6F9F7C05F929197`
- Built from source commit `cd83d0b3`

Verify the download with `sha256sum -c ahli-v0.1-alpha.1.apk.sha256` before
installing.

### Status

This is an **alpha**, distributed to testers. Nearby Bluetooth messaging works
without internet; internet messaging uses Nostr relays, which may retain
encrypted events and metadata. Push delivery needs a Firebase configuration,
live peer-to-peer testing needs real devices, and native Apple builds are not
shipped. Planned features shown on the website — Mesh LLM, Buzz plugin,
Chant Sync and fan profiles — are **not included in this alpha**; they are
future work. Read the in-app About and Privacy screens before relying on it.

Installer flow: <https://ahli.fans>
