# Static APK Analysis Report

## Scope and evidence

Inspected the user-supplied `WHATSAPP_MIC_original.apk` from `WHATSAPP_MIC_Repair_GitHub.zip` using ZIP integrity checks, manifest/DEX parsing, and JADX 1.5.7 decompilation. The original APK is preserved at `ORIGINAL/original-apk-reference.apk`.

This is static inspection only. No Android device, Logcat trace, Gradle/source project, or runtime instrumentation was available. Decompiled Java is approximate reconstructed output, not original source.

The uploaded repository archive contains 14 entries: the APK, a README, static-analysis report, repair-workflow note, bug-report issue template, and Windows/shell Logcat collection helpers. There is no separate source project or additional nested ZIP archive; the APK itself is ZIP-based and contains 422 entries. Both the uploaded archive and embedded APK passed ZIP integrity tests.

## Artifact integrity and identity

| Property | Finding |
|---|---|
| APK size | 4,261,848 bytes |
| SHA-256 | `f0d10f7339cfce5f06aace06e21880579618936c0e49364a949396508b1d8c53` |
| ZIP archive | `unzip -t` passed; 422 archive entries |
| Package | `com.grace.microphonj` |
| Version code | 7 |
| Version name | Unicode-branded label embedded in manifest |
| minSdk / targetSdk | 26 / 27 |
| compile SDK metadata | 36 |
| DEX | `classes.dex` (6,102,408 bytes; 4,963 classes), `classes2.dex` (407,456 bytes; 280 classes) |
| Resources | `resources.arsc` present (130,504 bytes); manifest and `res/` payloads present |
| Native libraries | No `lib/<abi>/` members found |
| App assets | `natives_sec_blob.dat`, `.iconFile`, `MontserratSans.otf`, baseline profiles |
| Build source | No Gradle files or original source in the supplied archive |

`cloneSettings.json` is a 14,508-byte base64-text payload whose decoded bytes are opaque binary, not parseable JSON. Its contents were not interpreted.

## Signing observations

`META-INF/CERT.RSA`, `CERT.SF`, and `MANIFEST.MF` are present. The embedded certificate is the generic Android debug-style certificate (SHA-256 fingerprint `A4:0D:A8:0A:59:D1:70:CA:A9:50:CF:15:C1:8C:45:4D:47:A3:9B:26:98:9D:8B:64:0E:CD:74:5B:A7:1B:F5:DC`). `jarsigner` reports a verified SHA-1/RSA v1 signature but warns that SHA-1 is disabled by the current JDK security policy and treats the JAR as unsigned under that policy. `apksigner` was unavailable, so Android APK Signature Scheme v2/v3 validity was not checked. This does not establish whether the APK installs or whether its signer matches any installed copy.

## Manifest and application components

- Application class: `com.grace.microphone.App`; its reconstructed `onCreate()` calls `NotifyChannels.init(this)`.
- Launcher: `com.grace.microphone.activities.MicActivity`.
- Microphone service: `com.grace.microphone.services.MicrophoneService`, non-exported, in process `:background`, declared with `microphone|mediaPlayback` foreground service types.
- Manifest includes `RECORD_AUDIO`, `MODIFY_AUDIO_SETTINGS`, `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_MICROPHONE`, and `FOREGROUND_SERVICE_MEDIA_PLAYBACK`. The reconstructed permission helper requests `RECORD_AUDIO` at runtime and adds notification permission on API 33+; it adds foreground-service subtype permissions on API 34+.
- Other declared permissions include phone state, wake lock, notification, network/Wi-Fi, Bluetooth, camera, storage, overlay, settings, and vendor/plugin permissions. These are observations, not proof of misuse or of a crash.
- AppCloner metadata is present, including an original-package identifier that decodes to `com.grace.microphone`; the installed clone identity is `com.grace.microphonj`. This identity mismatch is consistent with cloning/renaming metadata and must be preserved unless the owner explicitly requests otherwise.
- Binary manifest decoding found activities, services, receivers, and providers, including AndroidX WorkManager/Room and AppCloner components. Manifest parse succeeded; this is not runtime validation.

### Declared permissions

The decoded manifest declares the following 26 permissions:

`ACCESS_NETWORK_STATE`, `ACCESS_WIFI_STATE`, `BLUETOOTH`, `BLUETOOTH_ADMIN`, `CAMERA`, `CHANGE_WIFI_STATE`, `FLASHLIGHT`, `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_MEDIA_PLAYBACK`, `FOREGROUND_SERVICE_MICROPHONE`, `MODIFY_AUDIO_SETTINGS`, `POST_NOTIFICATIONS`, `READ_EXTERNAL_STORAGE`, `READ_LOGS`, `READ_PHONE_STATE`, `READ_SETTINGS`, `RECEIVE_BOOT_COMPLETED`, `RECORD_AUDIO`, `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS`, `SYSTEM_ALERT_WINDOW`, `USE_FINGERPRINT`, `VIBRATE`, `WAKE_LOCK`, `WRITE_SETTINGS`, `com.grace.microphone.DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION`, and `net.dinglisch.android.tasker.PERMISSION_RUN_TASKS`.

The custom permission names, legacy storage permission, and permissions for settings/overlay/network/device access were observed as declared; this report does not establish that the app uses each one at runtime or that the declarations cause a crash.

### Application components

App-specific manifest components include:

- Activities: `MicActivity` (launcher), `DynamicListActivity`, `SettingsActivity`, `SkinActivity`, `PluginEditConditionActivity`, and `PluginEditSettingActivity`.
- Service: `MicrophoneService` (non-exported, `:background`).
- Receivers: `MicrophoneWidgetProvider`, `HeadsetStateReceiver`, `PluginQueryReceiver`, and `PluginFireReceiver`.
- Providers: AndroidX `InitializationProvider` and AppCloner `DefaultProvider`.

The manifest also declares AndroidX WorkManager, Room, profile-installation, AppCloner, and other platform components. Full class-level behavior needs original source or careful per-component runtime analysis.

## Audio implementation map (reconstructed)

App-owned audio-related classes found include:

- `com.grace.microphone.services.MicrophoneService`
- `com.grace.microphone.encoders.MicrophoneEncoder`
- `com.grace.microphone.Speak2MicThread`
- `com.grace.microphone.helpers.EqualizerHelper`
- `com.grace.microphone.bundle.SessionConfig`
- `com.grace.microphone.helpers.PermissionHelper`

The reconstructed encoder configures `AudioTrack` and `AudioRecord`, copies captured PCM into playback, optionally feeds a `MediaCodec` encoder, adjusts gain/volume, and reports the `AudioTrack` session ID to the equalizer helper. The service initializes notification channels, settings, an encoder, equalizer settings, a foreground notification, headset receiver, call-state listener, and audio-focus helper.

`Speak2MicThread` contains a separate real-time audio loop and `AudioRecord`/`AudioTrack` setup path. The reconstructed `MicrophoneEncoder` obtains its session from its playback track; `EqualizerHelper` creates its `Equalizer` against that session ID and exposes preset/band operations. No `AudioRecord`/`AudioTrack` operation was exercised on hardware.

Static risks requiring confirmation are documented in `ANALYSIS/CRASH_REPORT.md`. The APK contains the relevant classes; their presence alone does not demonstrate that microphone code caused the reported crash.

## Decompilation limitations

JADX 1.5.7 processed the APK but ended with 74 decompilation errors. Decompiled listings are useful for tracing behavior but can contain inaccurate control flow or reconstructed names. No decompiled source is presented as identical to the source used to build the APK.

## Conclusion

No simple ZIP-container corruption was found. Static inspection cannot determine whether the APK installs, launches, or crashes on a Redmi A1+; it cannot confirm the crash root cause or certify microphone, equalizer, service, and background behavior.
