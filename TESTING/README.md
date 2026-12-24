# Testing Record

## Executed on the supplied artifact

- `unzip -t` on the supplied archive: passed.
- `unzip -t` on the original APK: passed.
- Android binary manifest decode and DEX parse: completed; package, SDK metadata, permissions, components, and class counts were extracted.
- JADX 1.5.7 static decompilation: completed with 74 errors; output is approximate reconstructed code and not a build.
- `jarsigner -verify`: reports a cryptographically verified SHA-1/RSA v1 signature, but warns SHA-1 is disabled by the current JDK policy. No `apksigner` binary was available to validate APK Signature Scheme v2/v3.
- SHA-256 of preserved reference APK: `f0d10f7339cfce5f06aace06e21880579618936c0e49364a949396508b1d8c53`.

## Not executed

- Android install/startup or UI verification.
- Microphone permission or AudioRecord/AudioTrack initialization.
- Audio processing, codec, equalizer, audio-session, service, or background tests.
- Redmi A1+ / Android 12 / 2 GB memory testing.
- Gradle build, lint, or Android unit tests (no source/build files supplied).

Do not interpret static inspection, archive integrity, or signature metadata as passing runtime tests.
