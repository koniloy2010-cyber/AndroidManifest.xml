# Build Status

A reproducible Android application build cannot be prepared from the supplied APK alone. The upload contains no Gradle project, original Java/Kotlin sources, resource source files, dependency versions, or authorized release signing material.

Do not rebuild from JADX output and call it a repair. Obtain the original project and crash trace, implement only the demonstrated fix, then run a debug build and device validation before any release build. Do not overwrite `ORIGINAL/original-apk-reference.apk`.

The tag-triggered workflow at `.github/workflows/android-release.yml` is ready to build an existing project once one is supplied. It expects a Gradle wrapper and `settings.gradle`/`settings.gradle.kts` at the repository root or under `APP/`, and runs `assembleRelease`. A pushed `v*` or numeric tag creates/updates a GitHub Release only after a signed release APK is found and verified. With the current files, the workflow reports the missing project and exits without publishing.

## Signing

The uploaded APK's embedded Android debug-style certificate is not a private release key. Never generate, commit, or request a private signing key in this repository. A new APK signed with a different key generally cannot update an app signed by the original key.

If the supplied app project requires private release signing, follow `BUILD/RELEASE_SIGNING.md`. The workflow can restore a keystore from GitHub Actions secrets to a temporary runner path, but the project's existing Gradle signing configuration must be adapted to use it. The build owner must validate the release certificate identity; `apksigner verify` checks APK signature validity, not ownership.
