# Build Instructions

## Current status

There is no Android source project in this repository. These commands cannot run successfully until the owner supplies the actual Android Studio project, Gradle wrapper, settings file, module build files, source/resources, and dependency configuration. No Gradle version, SDK build-tools version, or app module name is guessed here.

## After the original project is supplied

1. Preserve the reference APK and checksum under `ORIGINAL/`.
2. Place the original project at the repository root or under `APP/`; include its checked-in Gradle wrapper and settings file.
3. Configure and verify dependencies using the project's original versions. Do not reconstruct them from a decompilation.
4. Build debug first from the project directory:

   ```sh
   ./gradlew --no-daemon --stacktrace assembleDebug
   ```

5. Install and test the debug APK on Android 12 / Redmi A1+ before preparing release signing.
6. Configure release signing only with authorized credentials stored as GitHub Actions secrets; see `BUILD/RELEASE_SIGNING.md`.
7. Build and verify a release locally before tagging:

   ```sh
   ./gradlew --no-daemon --stacktrace assembleRelease
   apksigner verify --verbose path/to/release.apk
   ```

8. Push a version tag such as `v1.0.0`. `.github/workflows/android-release.yml` runs `assembleRelease`, collects APKs under the standard `build/outputs/apk/**/release/` paths, verifies signatures, uploads the artifact, and creates or updates the GitHub Release.

The workflow's current project discovery expects `gradlew` and `settings.gradle` or `settings.gradle.kts` at the repository root or in `APP/`. It fails explicitly if those files or release APK outputs are absent. It does not publish `ORIGINAL/original-apk-reference.apk` as a build product.
