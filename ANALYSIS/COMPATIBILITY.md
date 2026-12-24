# Android Compatibility Notes

## Target environment

Requested test environment: Android 12 on Redmi A1+ (2 GB RAM). No device or emulator was connected during this inspection; compatibility statements below are static observations, not test results.

## Manifest/API observations

- APK declares `minSdkVersion=26` and `targetSdkVersion=27`; Android 12 is API 31 and above the declared minimum.
- The manifest declares a non-exported `MicrophoneService` with `microphone|mediaPlayback` foreground-service types and the corresponding foreground-service permissions.
- Reconstructed service code calls a compatibility wrapper around `startForeground()`. Its API-gated behavior and runtime permission interactions have not been tested on the target device.
- `RECORD_AUDIO` is declared and the reconstructed app permission helper checks/request runtime permissions. A permission declaration does not mean the user granted it; denial, one-time permission, revocation, and the Android microphone privacy toggle remain runtime cases to test.
- Android 12 foreground-service background-start limits, process lifecycle, notification behavior, microphone privacy controls, and OEM battery management must be verified by reproducing the app's actual user flow. The manifest's older target SDK does not prove runtime compliance or a failure.

## Resource and memory observations

- Two DEX files contain 5,243 classes combined; no native ABI libraries were found.
- Packaged assets include a 563,952-byte opaque native/security blob, a 458,623-byte `.iconFile`, and baseline profiles. Their runtime memory impact cannot be inferred from compressed/archive sizes alone.
- The application has AndroidX, Kotlin/coroutines, WorkManager, Room, and AppCloner-related code in the DEX/manifest. No dependency manifest was supplied, so exact versions, dependency graph, and build reproducibility are unknown.
- No heap profile, startup trace, CPU trace, audio latency measurement, or low-memory test exists. Performance and stability on a 2 GB device are not established.

## Required device checks

On the Redmi A1+ / Android 12, verify installation and launch, permission grant/denial and recovery, starting/stopping microphone, app background/foreground transitions, screen lock, notification/service lifecycle, headset changes, equalizer/session changes, audio focus/call interruption, and low-memory/process recreation. Capture Logcat for each failure and record expected versus observed behavior.

No compatibility repair is recommended until a device trace or repeatable failure identifies the affected behavior.
