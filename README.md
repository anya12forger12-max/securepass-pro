# SecurePass Pro

An on-device credential generator and encrypted vault for Android, built with Flutter. Version `2.2.35+39` (`pubspec.yaml`).

SecurePass Pro creates passwords, passphrases, PINs, and UUID v4 values with OS-backed randomness, scores the results locally, and stores saved credentials in a vault encrypted on the device. There is no account server and no cloud sync of vault contents. The app does include consent-gated Google AdMob banners and initializes Firebase Crashlytics when Firebase is available, so it is best described as **offline-first for credentials**, not network-free.

## Features

- **Password generation** — configurable length; uppercase, lowercase, digits, symbols, extended symbols, and spaces; custom characters and exclusions; minimum per-class counts, minimum unique characters, maximum repeats, and optional "no consecutive" / "no sequential" rules.
- **Passphrases** — configurable word count, separator, capitalization, optional number and symbol, and prefix/suffix, drawn from the built-in word list in `credential_generator.dart`.
- **PINs and UUIDs** — configurable PIN length with optional repeated/sequential-digit avoidance, plus RFC 4122 v4 UUIDs.
- **Local analysis** — entropy, character distribution, pattern detection, and strength metrics under `lib/core/analysis/`.
- **Encrypted vault** — entries with title, username, URL, notes, tags, folders, favorites, workspaces, and search. The vault key is generated on the device and kept in keystore-backed `flutter_secure_storage`; there is no master password.
- **Local sign-in gate** — the registered email and a PBKDF2-HMAC-SHA256 digest (210,000 iterations, per-account random salt) live in app-private preferences. Legacy login records are migrated on first successful sign-in.
- **Encrypted backup** — a versioned envelope is placed on the clipboard. The key is not included, so restores are device-bound.
- **Clipboard hygiene** — copied values are cleared on a timer (30-second default) and can be cleared manually.
- **Privacy controls** — onboarding requires an explicit privacy-policy consent tick; AdMob banners are gated behind Google UMP consent and stay off until a definitive "can request ads" outcome; auto-lock and theme options are available in Settings.
- **Crash reporting** — Firebase Crashlytics is initialized only when Firebase initializes successfully; the app reports Flutter fatal errors.

## Build and run

Requires the Flutter SDK (`sdk: ^3.12.2` in `pubspec.yaml`) and an Android toolchain. `./install.sh` runs `flutter pub get` when a Flutter SDK is on `PATH`.

```bash
git clone https://github.com/anya12forger12-max/securepass-pro.git
cd securepass-pro
flutter pub get
flutter run

# Run the test suite
flutter test

# Android release artifacts
flutter build apk --release
# build/app/outputs/flutter-apk/app-release.apk

flutter build appbundle --release
# build/app/outputs/bundle/release/app-release.aab
```

Prebuilt signed APK/AAB releases are published at <https://github.com/anya12forger12-max/securepass-pro/releases>. The repository also contains iOS, macOS, Linux, Windows, and Web runner scaffolding; the documented release commands above target Android.

## Where things live

```text
lib/
├── core/          # crypto, entropy/strength analysis, errors, secure random
├── domain/        # entities, enums, repository interfaces
├── features/      # login, onboarding, generators, settings, workspace screens
├── infrastructure/# secure storage, logging, event bus, migration, lifecycle
├── services/      # vault, encryption, backup, restore, export/import, ads, privacy
├── themes/        # light/dark/custom themes
└── main.dart      # Firebase/Crashlytics setup and service initialization
android/, ios/, macos/, linux/, windows/, web/  # platform runners
test/              # widget and service tests
```

## Privacy notes and limitations

- Vault contents, generated passwords, and clipboard secrets are not uploaded by the application. AdMob may process the advertising ID, approximate IP-derived location, and ad interactions after consent; Firebase Crashlytics handles crash diagnostics when configured. See [PRIVACY.md](PRIVACY.md) and [PRIVACY_POLICY.md](PRIVACY_POLICY.md).
- Backups are **device-bound**: the encryption key stays in the origin device's secure storage and is never exported. Restoring on a different device is not supported, and losing the device/key can make a backup unrecoverable.
- The local email/password gate is a device access control, **not** the vault's master password and not a substitute for your OS screen lock.
- Platform configuration files (for Firebase/AdMob) are part of the repository. Keep real credentials out of source control; `.env.example` contains placeholders only.
- Use generated secrets only for accounts you own, store backups deliberately, and withdraw ad consent in Settings if you no longer want ad requests.

## License

Proprietary. All rights reserved. Copyright (c) 2026 the author of SecurePass Pro. Prebuilt release binaries distributed through GitHub Releases are provided for personal use; redistribution or use of source and binaries requires prior written permission from the copyright holder. See [LICENSE](LICENSE), [COOKIE_POLICY.md](COOKIE_POLICY.md), and [TERMS_AND_CONDITIONS.md](TERMS_AND_CONDITIONS.md).

Issues: <https://github.com/anya12forger12-max/securepass-pro/issues>.

## Quick start — 1 or 2 commands

```bash
./setup.sh          # install dependencies
./setup.sh run      # start the project (when a run target exists)
```

`setup.sh` detects this repository's build system and installs the right toolchain
dependencies. Use `./setup.sh test` to run the available checks. If a project has no
standard run target, the script prints the correct command from the sections above.
