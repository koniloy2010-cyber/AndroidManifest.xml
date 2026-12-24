# WHATSAPP_MIC APK Analysis Workspace

This repository preserves the supplied APK and records verified static-analysis results. It is **not a repaired application**: no original source project or Android crash trace was provided, so a crash cause cannot be confirmed and no code or APK has been patched.

## Contents

- `ORIGINAL/original-apk-reference.apk` — byte-for-byte reference copy of the APK from the supplied archive.
- `ANALYSIS/` — APK, crash, and Android compatibility reports.
- `TESTING/` — executed checks and outstanding device tests.
- `APP/`, `PATCHES/`, `BUILD/`, `REPAIRED/` — status and build instructions; no app source, repair patch, or rebuilt APK is present.
- `.github/workflows/` — archive integrity checks and tag-triggered APK release automation.
- `WHATSAPP_MIC_Repair_GitHub.zip` — original uploaded archive, retained unchanged.
- `WHATSAPP_MIC_REPAIR_FINAL.zip` — complete repository export, excluding Git internals and itself.
- `WHATSAPP_MIC_REPAIR_FINAL.zip.sha256` — checksum sidecar for the exported ZIP.

## Tag-triggered APK release workflow

`.github/workflows/android-release.yml` runs for pushed tags matching `v*` or numeric version tags such as `1.2.3`. It looks for a Gradle wrapper and settings file at the repository root or under `APP/`, sets up Java 17 and the Android SDK, runs `assembleRelease`, collects only release-variant APK outputs, verifies their signatures with `apksigner`, uploads them as a workflow artifact, and creates or updates the tag's GitHub Release using the repository's built-in `GITHUB_TOKEN`.

**This repository currently has no Gradle wrapper, Android source project, or build files.** Therefore a tag run will intentionally fail during project discovery and will not publish the untouched reference APK as though it had been built. Add the owner's real project (including its Gradle wrapper and settings file) before expecting APK publication. The workflow does not modify app source, permissions, UI, or audio behavior.

The workflow expects the Android release build to be configured and signed by the project. If release signing uses a private keystore, store the Base64-encoded keystore and passwords as GitHub Actions secrets (for example `ANDROID_KEYSTORE_BASE64`, `ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_ALIAS`, and `ANDROID_KEY_PASSWORD`), then configure the app's Gradle `signingConfig` to consume those secrets and restore the keystore to a temporary runner path. Do not commit the keystore or put secret values in Gradle files, workflow logs, or repository variables. No signing secrets are needed or used by the current repository because there is no app build configuration.

## Current diagnosis

The APK is ZIP-readable and contains the manifest, resources, two DEX files, and app-owned microphone/audio classes. Static inspection identified a **possible microphone-startup wait bug** in reconstructed `MicrophoneEncoder.startThread()`: initialization-failure returns in `run()` do not visibly signal the readiness fence awaited by the caller. This is a risk, not a confirmed crash root cause; it would concern microphone-service startup rather than prove a main-screen launch crash.

No `FATAL EXCEPTION` / `Caused by` trace, device reproduction, Android Studio project, Gradle configuration, or original source was included. See `ANALYSIS/CRASH_REPORT.md` for the required next evidence and why no fix was applied.

## Build and verification

There is no reproducible application build in this workspace because the source project and dependency versions are absent. Do not treat reconstructed JADX output as original source or a complete build project. Build status and instructions are in `BUILD/BUILD_README.md` and `BUILD/build-instructions.md`. Integrity checks can be run locally with:

```sh
sha256sum --check ORIGINAL/SHA256SUMS
unzip -tq ORIGINAL/original-apk-reference.apk
```

The integrity workflow runs those same checks. The release workflow can build and publish only after the actual source project is added. Runtime verification requires the target Redmi A1+ running Android 12 and must be recorded separately; see `TESTING/DEVICE_COMPATIBILITY.md`.

## Rights and signing

The source APK is included as the user-provided reference. No license is asserted for the application; confirm redistribution rights before publishing the binary elsewhere. The embedded certificate is an Android debug-style certificate using SHA-1, not a private release key. Never reuse it as a production signing credential. A rebuilt app signed with another key generally cannot update an installation signed by the original key.
