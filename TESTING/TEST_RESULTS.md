# Test Results

## Static artifact checks executed

- ZIP integrity test for the uploaded repository archive: passed.
- Recursive ZIP/APK archive inspection: top-level repository ZIP contains 14 entries; embedded original APK contains 422 entries. Both container integrity tests passed.
- SHA-256 verification of the preserved original APK: passed (`f0d10f7339cfce5f06aace06e21880579618936c0e49364a949396508b1d8c53`).
- Manifest decoding and DEX parsing: completed; package, SDK metadata, permissions, components, and class counts were extracted.
- JADX 1.5.7 static decompilation: completed with 74 decompilation errors. Decompiled listings are approximate and not source-identical.
- `jarsigner -verify`: reports verified SHA-1/RSA v1 signature metadata, but warns SHA-1 is disabled by the current JDK security policy. `apksigner` was unavailable for local validation of APK Signature Scheme v2/v3.
- GitHub Actions reference-integrity workflow: passed checksum and APK ZIP checks.
- Android release workflow: actionlint, YAML parsing, and embedded Bash syntax checks passed locally. No app build was run.

## Not executed

- Android install/startup, UI, permissions, microphone/audio, codec, equalizer, service, or background behavior.
- Redmi A1+ / Android 12 / 2 GB runtime, memory, or compatibility testing.
- Gradle build, lint, or Android unit tests: no Android source project, Gradle wrapper, build configuration, or dependency declarations were supplied.

No runtime test should be interpreted as passed. See `ANALYSIS/CRASH_REPORT.md` for missing evidence and the unconfirmed static risk.
