# Device Compatibility Status

## Requested device

- Device: Redmi A1+
- Android: 12 (API 31)
- Memory: 2 GB RAM

## Test status

No device or emulator was connected, and no runtime test was executed. Installation, launch, microphone permission, audio input/output, processing, equalizer, service lifecycle, background operation, memory use, and stability remain **unverified**.

Static manifest metadata declares min SDK 26 and target SDK 27, so API 31 is above the declared minimum. This fact alone does not establish runtime compatibility.

## Required device test plan

Once the original source is available and a verified debug build exists, test and record:

- clean install, upgrade constraints/signing, launch, and main interface
- `RECORD_AUDIO` grant, denial, revocation, and microphone privacy toggle
- microphone service start/stop, foreground notification, background/lock-screen use
- AudioRecord/AudioTrack initialization and playback routing with built-in mic, speaker, and headset
- audio processing settings, gain/volume/channel configuration, equalizer changes and audio session changes
- interruption/recovery for calls and audio focus; headset connect/disconnect
- process recreation, low-memory behavior, and repeated start/stop lifecycle
- Logcat exceptions, resource leaks, latency, and stability

Record Android build fingerprint, APK package/version/signer, exact steps, expected/observed results, and relevant redacted Logcat for every failure.
